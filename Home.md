# AWS 리소스 동적 관리 프로젝트

이 프로젝트는 python boto3를 이용하여 AWS의 리소스를 원격으로 관리하는 프로그램을 만드는 것을 목적으로 합니다.

EC2 인스턴스를 이용하여 HTCondor Pool을 구성하였습니다. Master와 Slave 노드로 구성되어 있고, Slave 노드는 계속 생성할 수 있습니다.