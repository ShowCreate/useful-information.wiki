
# 서버 생성을 위한 초기 세팅 
## 데이터 베이스 설정__
  

### CREATE DATABASE openss_prj;
### ----------------------------------------------------
### CREATE TABLE jobs (  
###   idx INT NOT NULL PRIMARY KEY AUTO_INCREMENT,  
###   inc VARCHAR(255),  
###   title VARCHAR(255),  
###   subject TEXT,  
###   qualification VARCHAR(255),  
###   terms VARCHAR(255),  
###   deadline DATE,  
###   img_link VARCHAR(255),  
###   domain VARCHAR(1000)  
### );
### ----------------------------------------------------
### CREATE TABLE contests (
###   idx INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
###   title VARCHAR(255) NOT NULL,
###   domain VARCHAR(255) NOT NULL,
###   info TEXT,
###   date_first DATE,
###   date_last DATE,
###   image_url VARCHAR(255)
### );

## 파이썬 모듈 설치 설정

pip install flask
pip install subprocess
pip install get_db_connection
pip install selenium
pip install webdriver_manager
pip install request
pip install jsonify

