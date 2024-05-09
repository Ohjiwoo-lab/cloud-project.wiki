# Alarm System

## Create Alarm

![ScreenRec_2024-05-09 15-14-58](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/d2bbf561-ec53-47d1-bd1e-df80a3ea6641)

알림은 `인스턴스 시작`, `인스턴스 중지`, `인스턴스 생성`, `인스턴스 종료`에 대해 설정할 수 있습니다. 인스턴스를 생성할 때, 즉 HTCondor Cluster에 Slave 노드가 추가될 때 등록된 이메일로 알림을 받겠다고 설정한 것입니다.

## Confirm Alarm

![ScreenRec_2024-05-09 15-20-30](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/5fa12b5a-ef74-496d-a637-ee0711c5ec41)

설정한 대로 인스턴스를 생성할 때 이메일로 알림을 받는 것을 확인할 수 있습니다.

## Modify Alarm

알림에 등록된 이메일을 추가하거나 삭제할 수 있습니다.

- 이메일 추가

    ![ScreenRec_2024-05-09 15-25-43](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/e7e3a7c8-5492-4a0f-88f5-a9cc0cd19a7e)

- 이메일 삭제

    ![ScreenRec_2024-05-09 15-26-47](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/50a84f6c-05fc-4ae9-98c6-3eccc885bd5f)

하나의 알림에 이메일을 여러 개 등록하면, 등록된 이메일 전체로 알림이 전송됩니다. AWS SNS는 Fan-out 아키텍처를 지원하기 때문에 동일한 메시지를 다양한 이메일로 받을 수 있습니다.

## Delete Alarm

![ScreenRec_2024-05-09 15-29-46](https://github.com/Ohjiwoo-lab/cloud-project/assets/74577768/2c0ff8da-57e1-4712-8c1a-c455428d3949)

알림을 삭제하면 더 이상 이메일을 받을 수 없습니다.

<hr/>

[Home](https://github.com/Ohjiwoo-lab/cloud-project/wiki)
[Architecture](https://github.com/Ohjiwoo-lab/cloud-project/wiki/Architecture)
[Manage HTCondor Cluster](https://github.com/Ohjiwoo-lab/cloud-project/wiki/HTCondor)