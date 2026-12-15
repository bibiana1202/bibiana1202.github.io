---
title: OLTP vs OLAP
date: "2026-12-15T09:52:29.935+09:00"
tags:
  - data-engineering
  - database
  - oltp
  - olap
draft: false
---
1. OLTP 란?
	- Online Transaction Processing (온라인 트랜잭션 처리)
	- 실시간으로 발생하는 업무 데이터를 처리하기 위한 시스템
	- 여러 사용자가 동시에 업무 데이터를 읽고 변경하는 환경![svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20%26quot%3Bsystem-ui%26quot%3B%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(255%2C%20255%2C%20255\)%22%20viewBox%3D%220%200%20340%20185%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%225%22%20y%3D%225%22%20width%3D%22100%22%20height%3D%2255%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%2255%22%20y%3D%2225%22%20text-anchor%3D%22middle%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3E%EC%9D%98%EC%82%AC%3C%2Ftext%3E%3Ctext%20x%3D%2255%22%20y%3D%2244%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%EC%B2%98%EB%B0%A9%20%EC%9E%85%EB%A0%A5%3C%2Ftext%3E%3Cpath%20d%3D%22M55%2060%20V80%20H170%20V100%22%20fill%3D%22none%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Crect%20x%3D%22120%22%20y%3D%225%22%20width%3D%22100%22%20height%3D%2255%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2225%22%20text-anchor%3D%22middle%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3E%EA%B0%84%ED%98%B8%EC%82%AC%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2244%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%ED%99%9C%EB%A0%A5%EC%A7%95%ED%9B%84%20%EA%B8%B0%EB%A1%9D%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2060%20V80%20H170%20V100%22%20fill%3D%22none%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Crect%20x%3D%22235%22%20y%3D%225%22%20width%3D%22100%22%20height%3D%2255%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22285%22%20y%3D%2225%22%20text-anchor%3D%22middle%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3E%EC%9B%90%EB%AC%B4%EA%B3%BC%3C%2Ftext%3E%3Ctext%20x%3D%22285%22%20y%3D%2244%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%EC%88%98%EB%82%A9%20%EC%B2%98%EB%A6%AC%3C%2Ftext%3E%3Cpath%20d%3D%22M285%2060%20V80%20H170%20V100%22%20fill%3D%22none%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Cpath%20d%3D%22M165%2094%20L170%20100%20L175%2094%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M105%20119%20C105%2098%20235%2098%20235%20119%20V151%20C235%20175%20105%20175%20105%20151Z%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%233b82f6%22%2F%3E%3Cellipse%20cx%3D%22170%22%20cy%3D%22119%22%20rx%3D%2265%22%20ry%3D%2213%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%22.18%22%20stroke%3D%22%233b82f6%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22145%22%20text-anchor%3D%22middle%22%20font-weight%3D%22600%22%20font-size%3D%2215%22%20fill%3D%22currentColor%22%3EEMR%20DB%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22159%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EINSERT%20%C2%B7%20UPDATE%20%C2%B7%20SELECT%3C%2Ftext%3E%3C%2Fsvg%3E|398](../../assets/data-engineering/oltp-vs-olap-44e760dbf2a8.png)
	- 예를 들어 의사가 환자에게 처방을 내리면 다음과 같은 SQL 실행
		```
		INSERT INTO prescriptions (
		    patient_id,
		    drug_code,
		    dose
		)
		VALUES (
		    1001,
		    'MED001',
		    500
		);
		```
		- OLTP의 핵심은 개별 업무를 빠르고 정확하게 처리하는 것
		- 주요 특징
			- 빈번한 INSERT,UPDATE,DELETE,SELECT
			- 짧은 트랜잭션
			- 다수 사용자의 동시 접근
			- ACID 및 데이터 정합성
			- 정규화 중심의 데이터 설계
2. OLAP 이란?
	- Online Analytical Processing (온라인 분석 처리)
	- 축척된 데이터를 여러 관점에서 분석하고 의사결정에 활용하기 위한 처리 방식
			![](../../assets/data-engineering/oltp-vs-olap-e4974d9d5bd5.png)
	- 예를 들어 교수님이 최근 5년간 연도별 당뇨병 진단 환자 수를 알고싶다고 요청
		```
		SELECT
		    YEAR(diagnosis_date) AS diagnosis_year,
		    COUNT(DISTINCT patient_id) AS patient_count
		FROM diagnoses
		WHERE diagnosis_code LIKE 'E11%'
		  AND diagnosis_date >= '2022-01-01'
		  AND diagnosis_date < '2027-01-01'
		GROUP BY YEAR(diagnosis_date)
		ORDER BY diagnosis_year;
		```
		- 개별 환자의 데이터를 등록하는 것이 아니라 여러 환자의 데이터를 읽고 집계하는 것이다.

3. OLTP 와 OLAP 비교![학습 이미지](../../assets/data-engineering/pasted-image-20261214160736.png)
	- OLPT와 OLAP는 특정 데이터베이스 제품의 이름이 아니라 데이터 처리 목적과 워크로드의 차이라는 점!
	- PostgreSQL 이나 Oracle 도 설계 방식에 따라 분석용으로 사용할수 있다.

4. 왜 병원은 EMR과 CDW를 분리할까?
	- 수백명의 의료진이 EMR을 사용하고 있는데 교수님이 최근 10년간의 검사 데이터 수천만 건을 분석한다고 한다.
	- ![](../../assets/data-engineering/oltp-vs-olap-a9bdaa025905.png)![](../../assets/data-engineering/oltp-vs-olap-46a23865e427.png)
	- 분리하는 이유
		- 성능 : 대용량 분석으로 인한 EMR 성능 저하 방지
		- 데이터 통합 : 여러 병원 정보시스템의 데이터 통합
		- 데이터 표준화 : 서로 다른 코드와 데이터 형식 통일
		- 이력 관리 : 과거 데이터 및 변경 이력 보존
		- 보안 : 연구 목적에 따른 접근통제 및 가명 처리

5. 데이터 엔지니어의 역할
	![학습 이미지](../../assets/data-engineering/pasted-image-20261214161304.png)
	![학습 이미지](../../assets/data-engineering/pasted-image-20261214161325.png)![학습 이미지](../../assets/data-engineering/pasted-image-20261214161359.png)