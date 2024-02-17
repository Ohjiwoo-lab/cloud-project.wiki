# 🏫 AWS 리소스 동적 관리 프로젝트

> AWS의 리소스를 원격으로 관리하는 프로그램

**사용 기술**
- AWS
- python
- boto3

프로그램의 전체 아키텍처는 다음과 같습니다.

![image](https://github.com/Ohjiwoo-lab/TIL/assets/74577768/77ade716-a620-4e2b-8174-b98630727fd2)

boto3를 통해 EC2 인스턴스를 조작할 수 있고, 알림을 설정해두었다면 SNS 서비스가 트리거되어 사용자에게 이메일이 발송되는 시스템입니다. 여기서 EC2 인스턴스 그룹은 `HTCondor Pool`을 구성합니다. 인스턴스가 추가되거나 삭제되면 HTCondor Pool은 자동으로 확장 및 축소합니다.

> HTCondor에 대해서는 따로 글을 작성할 것입니다.

## 초기 구성

HTCondor 구성을 위해 최소한 2개의 EC2 인스턴스가 필요합니다. 이는 각각 Master와 Slave 노드의 역할을 합니다.

> 업데이트 중입니다.