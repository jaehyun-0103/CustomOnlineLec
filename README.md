# 2024 한국공학대학교 졸업작품

#### 프로젝트 기간 : 2024.01.10 ~ 2024.03.23

<br>

<div align="center">
  <img width="200" alt="UUJJ logo" src="./.github/assets/logo.png">
  
  ### <strong>🐂 최고의 인강 서비스를 경험해보세요! 🐂</strong>
  <br>
</div>

## 프로젝트 개요

- 강사의 음성을 학습자가 원하는 음성으로 변환하고, 강사의 모습을 2D 아바타로 대체하는 기능을 포함한다.
- 학습자들이 보다 몰입감 있게 강의를 수강할 수 있도록 지원하며, 강사의 권리도 보호한다.


## 핵심 기능

- 음성 변환
  - RVC 모델을 활용하여 업로드된 강의의 강사 음성을 학습자가 원하는 음성으로 비동기 변환한다.
  - Flask·Celery·Redis 기반 비동기 처리로 음성 변환의 자연스러움과 안정적인 변환 파이프라인을 동시에 달성한다.

- 아바타 구현
  - Tensorflow.js를 사용하여 강사의 모습을 2D 아바타로 대체한다.
  - 브라우저 내에서 실시간으로 구현되어 성능과 사용 편의성을 동시에 확보한다.


[논문](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003198657)

<br>

## 🐇 Pages

### 🍎 메인페이지
  <img width="800" alt="메인페이지" src="./.github/assets/page-main.png">

### 🍎 영상 업로드 페이지
  <img width="800" alt="영상 업로드 페이지" src="./.github/assets/page-upload.png">

### 🍎 자막 수정 페이지
  <img width="800" alt="자막 수정 페이지" src="./.github/assets/page-subtitle.png">

### 🍎 강의 정보 입력 페이지
  <img width="800" alt="강의 정보 입력 페이지" src="./.github/assets/page-lecture-info.png">

### 🍎 강의 목록 페이지
  <img width="800" alt="강의 목록 페이지" src="./.github/assets/page-lecture-list.png">

### 🍎 영상 재생 페이지
  <img width="800" alt="영상 재생 페이지" src="./.github/assets/page-video-player.gif">

### 🍎 관리 페이지
  <img width="800" alt="관리 페이지" src="./.github/assets/page-admin.gif">

<br><br>

## 💻 System Architecture

<img width="800" alt="system architecture" src="./.github/assets/system-architecture.png">

<br><br>

## 💡 Tech stack

<div>

분야| 사용 기술|
:--------:|:------------------------------:|
**Frontend** | <img src="https://img.shields.io/badge/react-61DAFB?style=for-the-badge&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/javascript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"> <img src="https://img.shields.io/badge/-Redux-black?style=for-the-badge&logo=redux">
**Backend** | <img src="https://img.shields.io/badge/SpringBoot-6DB33F?style=for-the-badge&logo=Spring&logoColor=white"> <img src="https://img.shields.io/badge/Redis-%23DC382D?style=for-the-badge&logo=Redis&logoColor=white"/> <img src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=Celery&logoColor=white"> <img src="https://img.shields.io/badge/mysql-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
**DevOps** | <img src="https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=black"> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/Amazon_EC2-FF9900?style=for-the-badge&logo=Amazon-EC2&logoColor=black"> <br> <img src="https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white"> <img src="https://img.shields.io/badge/Amazon_RDS-527FFF?style=for-the-badge&logo=amazonrds&logoColor=white">
**etc** | ![Notion](https://img.shields.io/static/v1?style=for-the-badge&message=Notion&color=000000&logo=Notion&logoColor=FFFFFF&label=) ![Figma](https://img.shields.io/static/v1?style=for-the-badge&message=Figma&color=F24E1E&logo=Figma&logoColor=FFFFFF&label=) ![Postman](https://img.shields.io/static/v1?style=for-the-badge&message=Postman&color=FF6C37&logo=Postman&logoColor=FFFFFF&label=) <img src="https://img.shields.io/badge/swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black">

</div>

<br><br>

## 💾 ERD
<img width="800" alt="ERD" src="./.github/assets/erd.png">

<br><br>

## 📚 API

<div markdown="1">

<img width="800" alt="API 명세 1" src="./.github/assets/api-1.png">
<img width="800" alt="API 명세 2" src="./.github/assets/api-2.png">
  
</div>

<br><br>

## 👨‍👩‍👧‍👧 Member

| Name  | <center>조재현</center> | <center>유호선</center> | <center>조형준</center> | <center>유세정</center> |
| :-----: | :---------------------------------------: | :---------------------------------------: | :---------------------------------------: | :---------------------------------------: |
| Profile | <center><img width="150px" height="150px" alt="조재현" src="./.github/assets/member-jaehyun.png" /></center> | <center><img width="150px" height="150px" alt="유호선" src="./.github/assets/member-hoseon.png" /></center> | <center><img width="150px" height="150px" alt="조형준" src="./.github/assets/member-hyungjun.jpg" /></center> | <center><img width="150px" height="150px" alt="유세정" src="./.github/assets/member-sejeong.png" /></center> |
| Role    | <center>Team Leader<br>Frontend<br></center> | <center>Frontend</center> | <center>Backend<br>DevOps</center> | <center>Backend<br>DevOps</center> |
| GitHub  | <center>[@jaehyun-0103](https://github.com/jaehyun-0103)</center> | <center>[@hsyou1129](https://github.com/hsyou1129)</center> | <center>[@Tojaman](https://github.com/Tojaman)</center> | <center>[@Yoosejeong](https://github.com/Yoosejeong)</center> |
