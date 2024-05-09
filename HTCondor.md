# HTCondor Cluster 관리

## List Instances

![List Instances](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/7e825904-bc5c-46e9-bed7-5a1700dfeeb5)

현재 AWS에 생성되어 있는 EC2 인스턴스의 리스트를 출력합니다. 초기 구성으로 Master 노드와 Slave 노드가 1개씩 있는 것을 확인할 수 있습니다.

## Condor Status

![condor status](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/20cc2722-06af-4db5-9acb-5ef5c907ecb2)

HTCondor Cluster의 상태를 원격으로 확인할 수 있습니다. SSM Agent가 설치되어 있는 EC2 인스턴스에 SSM Run Command를 통해 `condor_status` 명령어를 수행한 뒤 그 결과를 출력합니다. 현재 Master 노드 1개와 Slave 노드 1개만 있으므로 2개가 표시되는데, 이후 Slave 노드가 추가됨에 따라 클러스터도 함께 확장될 것입니다.

<hr/>

[Home](https://github.com/Ohjiwoo-lab/cloud-project/wiki)

[Architecture](https://github.com/Ohjiwoo-lab/cloud-project/wiki/Architecture)