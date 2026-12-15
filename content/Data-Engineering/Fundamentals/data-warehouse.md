1. Data Warehouse 란?
	- 여러 원천 시스템에서 발생하는 데이터를 통합하고, 분석 및 의사결정에 활용할 수 있도록 구성한 데이터 저장소
	- OLAP가 데이터를 분석하는 처리 방식이라면, DW는 분석에 필요한 데이터를 관리하는 저장소 및 아키텍처 개념
	![[Pasted image 20261214161545.png|409]]
	- Oracle, PostgreSQL, Amazon Redshift, Snowflake 등의 기술을 사용하여 구축

2. Data Warehouse 의 4가지 특징
	- 데이터 웨어하우스 이론에서 빌 인먼(Bill Inmon) 이 정의한 대표적인 네가지 특징
	- Subject-Oriented (주체 지향성) : 환자, 질환, 진료 중심으로 데이터 구성
		- 기존 업무 시스템에서는 기능별로 데이터를 관리하지만, DW에서는 분석하고자 하는 주제를 중심으로 데이터를 구성
		- EMR에서는 진료, 처방, 검사 기능별로 데이터를 관리하지만, DW에서는 환자 한 명의 질병 진행 과정을 분석할 수 있도록 데이터 연결
	- Integrated (통합성) : EMR, OCS, 검사 시스템 데이터 통합
		- 서로 다른 시스템에서 사용하는 데이터 형식과 기준을 통일
		![[Pasted image 20261214161956.png]]
		- 이렇게 통합하는 과정에서 데이터 표준화와 ETL이 필요
	- Time-Variant(시계열성) : 환자의 10년간 검사 결과 이력 보존
		- 현재 데이터 뿐 아니라 과거 데이터와 변경 이려을 분석할 수 있도록 설계
		- 단순히 환자의 현재 검사 결과만 저장하는 것이 아니라, 시간에 딸느 변화도 분석할 수 있어야
	- Non-Volatile(비휘발성) : 분석용 데이터를 안정적으로 보존
		- OLTP 에서는 업무에 따라 데이터가 빈번하게 수정되지만, DW 에서는 분석 결과의 일관성과 이력 보존을 중요하게 생각, 물론 DW에서도 오류 수정이나 증분 적재를 위한 UPDATE, DELETE가 가능함

3. DW, CDW, EDW, Data Mart의 차이
	![[Pasted image 20261214162234.png]]![[Pasted image 20261214162252.png]]
	- CDW (Clinical Data Warehouse)
		- 임상 연구 및 의료 데이터 활용을 위해 구축하는 데이터 웨어 하우스
		- 예를 들어 다음과 같은 질문에 답할 수 있도록 데이터를 구성
			- 당뇨병 환자의 5년간 혈당 변화는?
			- 특정 약물을 처방받은 환자의 재입원율은?
			- 항암치료 전후 환자의 검사 결과는?
			- 수술 후 감염이 발생한 환자의 공통적인 특징은?
	- EDW (Enterprise Data Warehouse)
		- 임삭 데이터뿐 아니라 병원 경영에 필요한 다양한 데이터까지 통합하는 데이터 웨어 하우스
		- 진료 수익, 병동 가동률, 인건비, 의료장비 사용률, 환자 수 등을 종합적으로 분석
	- Data Mart
		- 전체 데이터 중 특정 목적에 필요한 데이터만 별도로 구성한 분석 환경
		- 예로 들어 전체 CDW에서 당뇨병 환자의 진단, 투약, 혈당 검사 데이터만 활용할 수 있도록 별도의 Data Mart를 만들수 있다.

4. Data Warehouse와 Data Lake의 차이
	- Data Warehouse
		- ![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(255%2C%20255%2C%20255\)%22%20viewBox%3D%220%200%20150%20120%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%228%22%20y%3D%225%22%20width%3D%2234%22%20height%3D%2225%22%20rx%3D%223%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%2F%3E%3Cpath%20d%3D%22M25%2030%20V45%20H75%20V55%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2258%22%20y%3D%225%22%20width%3D%2234%22%20height%3D%2225%22%20rx%3D%223%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%2F%3E%3Cpath%20d%3D%22M75%2030%20V45%20H75%20V55%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%22108%22%20y%3D%225%22%20width%3D%2234%22%20height%3D%2225%22%20rx%3D%223%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%2F%3E%3Cpath%20d%3D%22M125%2030%20V45%20H75%20V55%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2220%22%20y%3D%2255%22%20width%3D%22110%22%20height%3D%2258%22%20rx%3D%225%22%20stroke%3D%22%230d9488%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.08%22%2F%3E%3Cpath%20d%3D%22M20%2069.5%20H130%22%20stroke%3D%22%230d9488%22%20stroke-opacity%3D%22.55%22%2F%3E%3Cpath%20d%3D%22M20%2084%20H130%22%20stroke%3D%22%230d9488%22%20stroke-opacity%3D%22.55%22%2F%3E%3Cpath%20d%3D%22M20%2098.5%20H130%22%20stroke%3D%22%230d9488%22%20stroke-opacity%3D%22.55%22%2F%3E%3Cpath%20d%3D%22M47.5%2055%20V113%22%20stroke%3D%22%230d9488%22%20stroke-opacity%3D%22.55%22%2F%3E%3Cpath%20d%3D%22M75%2055%20V113%22%20stroke%3D%22%230d9488%22%20stroke-opacity%3D%22.55%22%2F%3E%3Cpath%20d%3D%22M102.5%2055%20V113%22%20stroke%3D%22%230d9488%22%20stroke-opacity%3D%22.55%22%2F%3E%3C%2Fsvg%3E)
		- 분석하기 좋도록 구조화 되고 정제된 데이터 중심
		- 분석 및 통계
		- 정형 데이터 중심
		- Schema-on-Write 중심 : 데이터를 저장할 때 미리 정의된 구조에 맞추는 방식
		- RedShift, Snowflake
		- 진료,검사,처방 통계
	- Data Lake
		- ![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(255%2C%20255%2C%20255\)%22%20viewBox%3D%220%200%20150%20120%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%225%22%20y%3D%2231%22%20width%3D%22140%22%20height%3D%2282%22%20rx%3D%2215%22%20stroke%3D%22%233b82f6%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%22.1%22%2F%3E%3Crect%20x%3D%2210%22%20y%3D%2244%22%20width%3D%2236%22%20height%3D%2223%22%20rx%3D%224%22%20stroke%3D%22%233b82f6%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2228%22%20y%3D%2259%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3ECSV%3C%2Ftext%3E%3Crect%20x%3D%2257%22%20y%3D%2244%22%20width%3D%2236%22%20height%3D%2223%22%20rx%3D%224%22%20stroke%3D%22%233b82f6%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2275%22%20y%3D%2259%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EJSON%3C%2Ftext%3E%3Crect%20x%3D%22104%22%20y%3D%2244%22%20width%3D%2236%22%20height%3D%2223%22%20rx%3D%224%22%20stroke%3D%22%233b82f6%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%22122%22%20y%3D%2259%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%EC%98%81%EC%83%81%3C%2Ftext%3E%3Crect%20x%3D%2210%22%20y%3D%2279%22%20width%3D%2236%22%20height%3D%2223%22%20rx%3D%224%22%20stroke%3D%22%233b82f6%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2228%22%20y%3D%2294%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%EB%A1%9C%EA%B7%B8%3C%2Ftext%3E%3Crect%20x%3D%2257%22%20y%3D%2279%22%20width%3D%2236%22%20height%3D%2223%22%20rx%3D%224%22%20stroke%3D%22%233b82f6%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2275%22%20y%3D%2294%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EPDF%3C%2Ftext%3E%3Crect%20x%3D%22104%22%20y%3D%2279%22%20width%3D%2236%22%20height%3D%2223%22%20rx%3D%224%22%20stroke%3D%22%233b82f6%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%22122%22%20y%3D%2294%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EDB%3C%2Ftext%3E%3Cpath%20d%3D%22M30%204%20V25%20M75%204%20V25%20M120%204%20V25%22%20stroke%3D%22%2394a3b8%22%2F%3E%3C%2Fsvg%3E)
		- 다양한 형식의 원본 및 가공 데이터를 유연하게 저장
		- 다양한 데이터 저장 및 활용
		- 정형,반정형,비정형
		- Schema-on-Read 중심 : 저장된 데이터를 읽고 활용할 때 필요한 구조를 적용하는 방식
		- AWS S3, Azure Data Lake Storage
		- 의료 영상, 임상 기록, AI 학습 데이터

5. AWS 구현
	- ![[Pasted image 20261214162930.png|498]]