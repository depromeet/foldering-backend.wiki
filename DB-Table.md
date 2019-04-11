DB 테이블

![Foldering DB Table](https://user-images.githubusercontent.com/23554779/55964321-7c8a9580-5caf-11e9-9aec-8ea870483f11.png)


DB Table SQL문 (Model로 구현 아직 안해서 SQL문만 첨부)
```
-- 테이블 순서는 관계를 고려하여 한 번에 실행해도 에러가 발생하지 않게 정렬되었습니다.

-- Folder Table Create SQL
CREATE TABLE Folder.Folder
(
    `folder_uid`    INT            NOT NULL    AUTO_INCREMENT COMMENT '폴더 uid', 
    `folder_name`   VARCHAR(45)    NOT NULL    COMMENT '폴더 이름', 
    `created_date`  DATETIME       NOT NULL    COMMENT '폴더 생성 날짜', 
    `folder_owner`  INT            NOT NULL    COMMENT '폴더 소유자(생성자)', 
    PRIMARY KEY (folder_uid)
);


-- User Table Create SQL
CREATE TABLE Folder.User
(
    `user_uid`      INT            NOT NULL    AUTO_INCREMENT COMMENT '사용자 uid', 
    `user_email`    VARCHAR(45)    NOT NULL    COMMENT '사용자 이메일', 
    `user_profile`  VARCHAR(45)    NULL        COMMENT '사용자 프로필 사진', 
    PRIMARY KEY (user_uid)
);

ALTER TABLE Folder.User
    ADD CONSTRAINT FK_User_user_uid_Folder_folder_owner FOREIGN KEY (user_uid)
        REFERENCES Folder.Folder (folder_owner) ON DELETE RESTRICT ON UPDATE RESTRICT;


-- Participate Table Create SQL
CREATE TABLE Folder.Participate
(
    `user_uid`    INT    NOT NULL    COMMENT '사용자 uid', 
    `folder_uid`  INT    NOT NULL    COMMENT '폴더 uid'
);

ALTER TABLE Folder.Participate
    ADD CONSTRAINT FK_Participate_user_uid_User_user_uid FOREIGN KEY (user_uid)
        REFERENCES Folder.User (user_uid) ON DELETE RESTRICT ON UPDATE RESTRICT;

ALTER TABLE Folder.Participate
    ADD CONSTRAINT FK_Participate_folder_uid_Folder_folder_uid FOREIGN KEY (folder_uid)
        REFERENCES Folder.Folder (folder_uid) ON DELETE RESTRICT ON UPDATE RESTRICT;


-- Include Table Create SQL
CREATE TABLE Folder.Include
(
    `folder_uid`  INT             NULL        COMMENT '폴더 uid', 
    `photo_uid`   INT             NULL        COMMENT '자료 uid', 
    `url`         VARCHAR(255)    NULL        COMMENT '사진 URL / 텍스트/ URL (사진의 경우 S3 URL)'
);

ALTER TABLE Folder.Include
    ADD CONSTRAINT FK_Include_folder_uid_Folder_folder_uid FOREIGN KEY (folder_uid)
        REFERENCES Folder.Folder (folder_uid) ON DELETE RESTRICT ON UPDATE RESTRICT;



```
