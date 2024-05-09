# 🏫 AWS 리소스 동적 관리 프로젝트

> AWS EC2 인스턴스로 HTCondor Cluster를 구축한 뒤, 파이썬 SDK인 boto3로 클러스터를 동적으로 관리하는 프로그램

HTCondor는 유휴한 컴퓨팅 자원을 마치 하나의 자원처럼 활용할 수 있는 클러스터링을 구현하기 위한 소프트웨어 프레임워크로, 계산 집약적인 작업을 병렬 처리하기 위한 시스템입니다. AWS의 EC2 인스턴스로 HTCondor 클러스터를 구축하여 계산 집약적인 작업을 수행하고, 클러스터의 상태를 원격으로 확인하며, 클러스터에 변화가 있을 때 이메일 알림을 받을 수 있는 기능을 가지고 있습니다.

이는 대학교 4학년 `클라우드 컴퓨팅` 교과목을 수강할 당시 진행했던 작은 프로젝트이고, 이후 지속적으로 기능 추가 및 아키텍처 개선 작업을 진행하고 있습니다.

자세한 내용이 궁금하다면 아래를 참고해주세요!

- [Architecture](https://github.com/Ohjiwoo-lab/cloud-project/wiki/1.-Architecture)

- [Manage HTCondor Cluster](https://github.com/Ohjiwoo-lab/cloud-project/wiki/2.-HTCondor)

    - [List Instance](https://github.com/Ohjiwoo-lab/cloud-project/wiki/2.-HTCondor#list-instances)
    - [Condor Status](https://github.com/Ohjiwoo-lab/cloud-project/wiki/2.-HTCondor#condor-status)
    - [Add Instance](https://github.com/Ohjiwoo-lab/cloud-project/wiki/2.-HTCondor#add-instance)
    - [Stop Instance](https://github.com/Ohjiwoo-lab/cloud-project/wiki/2.-HTCondor#stop-instance)
    - [Terminate Instance](https://github.com/Ohjiwoo-lab/cloud-project/wiki/2.-HTCondor#terminate-instance)

- [Alarm System](https://github.com/Ohjiwoo-lab/cloud-project/wiki/3.-Alarm-System)

    - [Create Alarm](https://github.com/Ohjiwoo-lab/cloud-project/wiki/3.-Alarm-System#create-alarm)
    - [Confirm Alarm](https://github.com/Ohjiwoo-lab/cloud-project/wiki/3.-Alarm-System#confirm-alarm)
    - [Modify Alarm](https://github.com/Ohjiwoo-lab/cloud-project/wiki/3.-Alarm-System#modify-alarm)
    - [Delete Alarm](https://github.com/Ohjiwoo-lab/cloud-project/wiki/3.-Alarm-System#delete-alarm)

- [Connect Instance](https://github.com/Ohjiwoo-lab/cloud-project/wiki/4.-Connect-Instance)
