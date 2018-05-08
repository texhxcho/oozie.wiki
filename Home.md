Welcome to the oozie wiki!

강사 : 박정인M Metatron Project 담당

# Oozie 란
- Wokrflow Schedule 시스템
- Wokrflow 자동화를 위한 Tool
- 바로 실시간 처리되기 보다 상황을 보고 Scheduling 하는 기능이 있어서 장점임
- Actual Job 은 은 Hadoop Cluster 의 DATA Node 상에서 돌아야 하기 때문에 HDFS 에 있어야 함

### application file structure : 모두 HDFS 상에 저장되어 있음
- workflow.xml
- job.properties
- lib/..
- /usr/oozie/share/lib

## Architecture
* Oozie 의 가장 큰 장점은 Coodinator 와 Bundle 기능이다 당연희 workflow 는 기본이고

### 사례 공유
IBM 테이블 200 여개를 하나의 workflow 를 가지고 200여개의 Coodinator 를 가지고 실행할 수 있다
이걸 한번에 묶어서 실행할수 있게 하는게 Bundle 임 

- 언제 어떻게 어떤 주기로 할거야? Coodinator 임
- workflow 안에 각각의 job.properties 가 있다
- 기본적으로 workflow.xml 과 job.properties 로 실행된다

~~~
--> PREP
PREP --> RUNNING | KILLED
RUNNING --> SUSPENDED | SUCCEEDED | KILLED | FAILED
SUSPENDED --> RUNNING | KILLED
~~~

* Apache Bigtop Repo 를 활용하는 방법도 있음

## 실습
- 실습용 hortonworks sandox 다운로드 : https://ko.hortonworks.com/downloads/#sandbox
- /etc/hosts 에 127.0.0.1 로 도메인 등록
- 127.0.0.1:8888 로 접근하여 Ambari 로 들어가서 admin/hadoop 로 로그인
- Oozie > config > Custom oozie-site > 하단의 Add Property 를 클릭해 > oozie.processing.timezone=GMT+0900 설정 
- ssh root@127.0.0.1:2222  / hadoop 으로 접속
- 실습파일인 stage_data.zip 을 unzip 으로 압축을 푼후 다음 명령으로 hdfs 에 / 에 저장
~~~
unzip stage_data.zip
hadoop fs -put stage_data /
hadoop fs -ls /stage_data
~~~

## 프로젝트 사례
규소를 길게 기둥으로 만들어서 그걸 slicing 해서 화확약품 으로 부식을 반복해서 하는 작업 : 반도체 한개 나오는데 정말 오랜 시간이 소요됨
하이닉스 프로젝트 중에 반도체 공정이 40일 정도 걸리는데, 어떤 환경일 때 가장 잘 만들어지더라
이때 센싱 기계가 짧은 텀으로 잘 검출해야 (기존 5초) 빨리 해당 공정의 반도체를 빨리 교체해야 40일까지 자리 차지하는 일을 막을 수 있으므로
이 골드 패턴을 찾아야 가능함

IBK 의 BigData 는 걍 자기네가 BigData 를 한다는 것 자체가 마케팅으로 활용되는 부분이므로 별 의미가 없는 프로젝트였다
데이터에 대한 분석보다는 BigData 시스템 구축에만 더 관심이 많고, 그데이터를 모으는데만 관심이 많음
T map 운전습관 점수를 빨리 계산하기 위한 시스템 구축중임


### oozie 디렉토리
~~~
cd /usr/hdp/current/oozie-server
vi conf/oozie-site.xml

<property>
    <name>oozie.processing.timezone</name>
    <value>GMT+0900</value>
</property>
~~~


### extjs library 추가
- oozie 는 기본적으로 WEB UI 가 없으나 모니터링 용으로 ext.js 를 사용함
- job 의 실행결과 정도를 보는데 사용함
~~~
cp ext-2.2.zip /usr/hdp/current/oozie-server/libext/.
cd /usr/hdp/current/oozie-server/ bin/oozie-setup.sh prepare-war
~~~

## Workflow
- oozie 설정 파일은 모드 HDFS 상에 있어야 햠
- 실제 동작시엔 remote 의 Data Node 에 복사되어 실행된다고 보면 됨

### Sqoop action
- RDBMS 에서 데이터 가져올때 용이함

### distcp
- 분삭 copy 명령어
- IBK 의 경우, 수집과 분석 Cluster 를 별도로 관리했었다, 이럴때 distcp 명령어를 사용하면 된다.

### Spark Action
- Spark Application 을 실행함

### Custom Action
- 직접 사용자가 만들수 있는 Action
- org.apache.oozie.ActionExecutor 를 override 해서 구현
- 거의 사용할 일이 없음, shell / ssh / java / python 코드로 해결 가능함


# Oozie Cli

### 


### Hive Partition
- Hive 는 파일 기반 테이블 구조로 file 전체를 검색해야 하는 약점이 존재함.
- 이를 물리적(Directory)으로 나누어서 성능을 개선함
- 일반적으로 DB 는 테이블을 생성한 후 insert 하게 되는데, HIVE 는 파일을 저장한 후 나중에 META 정보를 기반으로 조회하는 방식을 사용한다.
![](http://files.cloudera.com.s3.amazonaws.com/images/Blog_Images/image1-neauro-rat-hadoop-blog.png)

### lecture 1 실습
- https://github.com/teddyPark/oozielecture/blob/master/lecture_01