# HTCondor Cluster 관리

## List Instances

![List Instances](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/899a8ce0-5d49-4135-8b06-024d6fe3f2c1)
ets/74577768/3ab85152-6fb5-41f3-a226-95dbe7566fb7)

현재 AWS에 생성되어 있는 EC2 인스턴스의 리스트를 출력합니다. 초기 구성으로 Master 노드와 Slave 노드가 1개씩 있는 것을 확인할 수 있습니다.

## Condor Status

![Condor Status](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/b1a13e97-a2a6-4a4f-a83b-738d70b8be79)

HTCondor Cluster의 상태를 원격으로 확인할 수 있습니다. SSM Agent가 설치되어 있는 EC2 인스턴스에 SSM Run Command를 통해 `condor_status` 명령어를 수행한 뒤 그 결과를 출력합니다. 현재 Master 노드 1개와 Slave 노드 1개만 있으므로 2개가 표시되는데, 이후 Slave 노드가 추가됨에 따라 클러스터도 함께 확장될 것입니다.

## Add Instance

![Add Instance](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/298f8d68-3567-43df-bcbc-417bd3c522c3)

미리 만들어둔 Slave AMI를 통해 새로운 Slave 노드를 생성했습니다.

![Condor Status](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/ea98f2be-6334-4d5e-a8c5-5d7d987fe0ab)

새로운 Slave 노드가 생성됨에 따라 HTCondor Cluster도 2개에서 3개로 변경되었습니다.

## Stop Instance

![Stop Instance](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/b777ae46-ee9e-41a3-9be9-fc200acddaf2)

Slave 노드 중 하나를 중지한 결과 HTCondor Cluster에도 변화가 생긴 것을 확인할 수 있습니다.

![ScreenRec_2024-05-09 15-06-53](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/07dc2a00-7e18-4f68-9702-3ab5cf58d357)

Master 노드는 클러스터를 관리하는 역할이기 때문에 중지하거나 종료할 수 없습니다.

## Terminate Instance

![ScreenRec_2024-05-09 15-08-38](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/b6aed39a-ce46-47ec-bcb7-ed6fe13f9ddd)

Slave 노드를 종료하는 기능입니다. 완전히 종료되면 더 이상 인스턴스 목록으로 출력되지 않습니다.

<hr/>

[Home](https://github.com/Ohjiwoo-lab/cloud-project/wiki)

[Architecture](https://github.com/Ohjiwoo-lab/cloud-project/wiki/Architecture)