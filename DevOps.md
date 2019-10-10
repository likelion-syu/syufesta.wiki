본 홈페이지의 개발 및 운영, 배포에 관한 사양을 설명하는 페이지입니다.  

## 1. 서버 사양 및 배포

본 홈페이지는 아마존의 AWS를 사용했습니다. 모두 프리티어 사양으로 사용했으며, 사용한 항목은 아래와 같습니다. 

 - EC2 : Amazon Linux/2.9.2
 - RDS : MySQL Community
 - S3 
 - Elastic Beanstalk

### 1.1. EC2  
 : 실제로 Django가 실행될 가상 컴퓨터입니다. python이 설치되어있으며, 환경설정은 EB(Elastic Beanstalk)에서 진행합니다.  
### 1.2. RDS   
 : 데이터베이스가 설치되어있는 서버입니다. mysql을 사용중이며 'snapshot'기능을 통해 현재 상태를 24시간에 한번씩 백업을 남겨둡니다.  
### 1.3. S3  
 : 이미지, 아이콘등의 일부 소스를 저장하고 있습니다. 데이터베이스에서는 실제 이미지 파일등을 저장하지 않고, 이곳에 저장되어있는 주소를 저장해두고 있습니다. EB에서 버전을 업로드할때 이곳에 소스를 백업해두기도 합니다.   
### 1.4. Elastic Beanstalk  
 : 위 항목들에 대한 관리와 배포를 책임져주는 매니저 역할을 합니다. EC2에 자동적으로 python 환경을 조성하고 django 배포에 필요한 환경 설정을 도맡습니다.  
### 1.5. Route53  
 : 도메인 관리를 맡습니다. cafe24를 통해 구입한 도메인은 해당 기능을 통해 실제 서비스로 연결되게 됩니다.   

#### 덧 
 - EB를 통해 배포할 경우 Staticfiles의 경로를 따로 EB 측에 알려주어야 했습니다. conf파일에 직접 명시해줄 수 있었으나, cli를 사용하지 않았기때문에 '구성'메뉴에서 직접 지정해주었습니다. 
 - EB에서 직접 연결되는 RDS를 생성할 수 있는 것으로 보이나 EC2 + RDS만 가지고 먼저 작업 한후 EB로 옮겨왔기에 별도로 서버를 생성하지는 않았습니다. 
 - 후에 도메인 파트에서 언급하겠지만 EB의 어플리케이션을 생성할 경우 자동적으로 Load Banlancer를 생성해주어 그 곳을 통해 ssl을 연결할 수 있는데, 이번 경우에는 EB에서 자동으로 Load Balancer를 생성하는 옵션을 선택하지 않았기 때문인 것인지 생성되지 않았기에 별도의 서비스를 사용했습니다. 

#### 참고 URLS 
 - [AWS EB Document](https://docs.aws.amazon.com/ko_kr/elasticbeanstalk/latest/dg/create-deploy-python-django.html)  
 - [도메인 연결 및 https](https://kokohapps.tistory.com/entry/Elastic-Beanstalk-%EB%A1%9C-%EC%84%9C%EB%B2%84%EC%9A%B4%EC%98%81%ED%95%98%EA%B8%B0-2-%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%97%B0%EA%B2%B0-HTTPS-%EC%97%B0%EA%B2%B0)


## 2. 서버 구조 

![구조 설명 이미지](https://elasticbeanstalk-ap-northeast-2-894674552152.s3.ap-northeast-2.amazonaws.com/images/desc.png)

기본적인 서비스의 구조는 위 그림과 같습니다. ElasticBeanstalk에서 대부분의 자원을 관리해주는 모양새를 띕니다. 개발 당시에는 EB Cli설정이 원할하지 못해 직접 zip파일을 업로드하여 사용했으며 매번 파일들은 s3에 백업되었습니다. 업로드된 zip파일은 자동으로 ec2로 배포됩니다. 

## 3. 도메인과 ssl 

### 3.1. 도메인 
도메인은 cafe24에서 구입하였으며, AWS Route53에 새로운 항목을 생성하고 네임서버를 등록하여 사용했습니다. Route53에서 원하는 도메인을 등록한 후 AWS측의 네임서버를 입력해주는 방식으로 작업되었습니다. 

### 3.2. ssl 
SSL 인증서 적용과 데이터 캐싱은 Cloudflare를 사용하였습니다. Clouflare는 아래와 같은 기능을 제공합니다.  

- 불법적인 요청(DoS 등) 방어
- 데이터 캐싱  
- 무료 SSL 인증서 발급 및 적용

로그인 파트와 특정 소스에서 SSL 인증서가 필요했으므로 Cloudflare를 통하여 무료 인증서를 적용하였습니다. 

#### 덧 
 - AWS의 CloudFront를 사용할 수 있었겠으나, 당시 EB앱에 Load Balancer설치가 되어있지 않았고 CloudFront는 Load Balancer에 설치하는 항목이었기에 정상적으로 작동하지 않아 Cloudflare를 사용하게 되었습니다.

#### 참고 URLS
 - [도메인 & Route 53](https://teddylee777.github.io/aws/%EC%95%84%EB%A7%88%EC%A1%B4AWS-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%97%B0%EA%B2%B0%ED%95%98%EA%B8%B0)
 - [Cloudflare 적용](https://blog.nare.me/9)

## 4. 소스 제어 
소스 제어는 코드 공유를 위해 Github를 사용했습니다. Github의 Organization을 만들어 하위에 프로젝트를 만든 후 해당 프로젝트를 업로드하여 공유하였습니다. Contrubutor는 자연스럽게 해당 Organization에 포함된 모든 구성원으로 설정되었습니다. 

### 4.1. 브랜치 
![브랜치 구성](https://elasticbeanstalk-ap-northeast-2-894674552152.s3.ap-northeast-2.amazonaws.com/images/desc2.png)
브랜치는 위 그림과 같이 'master' , 'dev' , 'compete' , 'festival' , 'hotfix' 브랜치로 나누어 사용하는 것을 기본으로 했습니다. 각 브랜치의 역할은 아래와 같습니다.

 - master : 배포용 브랜치. 확정된 항목만 master에 merge되도록 함 
 - dev : 개발용 브랜치, 각 파트의 작업 내용을 한곳에 모아 테스트를 해볼때 사용한 브랜치 
 - compete : 체육대회 항목을 작업할 때 작업 내용들이 모이는 브랜치
 - festival : 축제 항목을 작업할 때 작업 내용들이 모이는 브랜치
 - hotfix : 1차 배포 이후 핫픽스에 사용한 브랜치

### 4.2. 이슈 관리 
 이슈 관리는 'issue'기능과 'milestone'기능을 활용했습니다. 개발이 완료된 이후부터 사용하기 시작했습니다. 1차 내부 개발이 완료된 직후 오류 사항들은 모두 issue의 'bug' label을 달아 남겨두었으며 각 담당 작업자를 지정해 작업하도록 하였습니다.    
milestone 기능은 해당 이슈들의 due date와 목적을 만들어 줬습니다. '1차 배포'라는 이름에 1차 공개 일자를 지정하고 필요한 수정사항들을 추가로 묶어두어 이슈 관리에 참고하였습니다. 그 밖에도 추가적으로 발생하는 수정사항들은 'enhancement' label로 묶어서 관리하였습니다.   
모든 이슈는 템플릿을 미리 작성하여 사용되었습니다. 

#### 참고 URL 
- [깃허브 이슈 템플릿](https://cheese10yun.github.io/github-proejct/)