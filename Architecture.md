# Architecture

![image](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/27e11faf-0688-4373-80e6-3c50f6f8aca7)

아키텍처는 다음과 같은 방식으로 동작합니다.

1. EC2 인스턴스 2개로 HTCondor cluster를 구축합니다.

    - 현재는 수동으로 만들어야하지만, Terraform과 Ansible을 통해 자동화하기 위해 구현중입니다.
    - 클러스터에 EC2 인스턴스가 추가되거나 삭제되면 HTCondor Pool이 자동으로 확장 및 축소합니다.

2. 사용자가 클러스터에 일어나는 특정 작업에 대한 알림을 설정합니다.

    - 알림을 설정하면 해당 이벤트와 관련된 EventBridge, SNS Topic이 생성됩니다.
    - 사용자는 이메일을 등록해야 합니다.
    - 알림은 클러스터 내 인스턴스 추가, 인스턴스 종료, 인스턴스 중지, 인스턴스 시작 작업에 대해 설정할 수 있습니다.

3. 알림으로 설정한 작업을 프로그램을 통해 수행합니다.

4. HTCondor Cluster에서 일어나는 모든 작업이 CloudTrail로 기록됩니다.

5. EventBridge는 CloudTrail 기록으로부터 알림이 설정된 작업을 인식합니다.

6. EventBridge는 SNS로 메시지를 게시합니다.

7. SNS에 의해 수행한 작업에 대한 알림 이메일을 발송합니다.

초기에는 설정된 알림이 있는지 일일이 살펴보았지만, 코드가 비효율적이라는 생각이 들어 EventBridge를 이용한 `이벤트 기반 아키텍처`를 도입했습니다.

<hr/>

[Home](https://github.com/Ohjiwoo-lab/cloud-project/wiki)

[Manage HTCondor Cluster](https://github.com/Ohjiwoo-lab/cloud-project/wiki/HTCondor)