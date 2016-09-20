
DROP DATABASE IF EXISTS `mysite`;

CREATE DATABASE `mysite` DEFAULT CHARSET `utf8`;

USE `mysite`;

CREATE TABLE `member` (
	`id`		INT				NOT NULL		AUTO_INCREMENT,
	`user_id`	VARCHAR(30)		NOT NULL,
	`user_pw`	VARCHAR(150)	NOT NULL,
	`user_name`	VARCHAR(50)		NOT NULL,
	`email`		VARCHAR(150)	NOT NULL,
	`tel`		VARCHAR(20)		NOT NULL,
	`postcode`	VARCHAR(10)			NULL,
	`addr1`		VARCHAR(150)		NULL,
	`addr2`		VARCHAR(150)		NULL,
	`reg_date`	DATETIME		NOT NULL,
	`edit_date`	DATETIME		NOT NULL,
	PRIMARY KEY(`id`)
) ENGINE=InnoDB DEFAULT CHARSET `UTF8`;

DROP TABLE IF EXISTS bbs_comment;
DROP TABLE IF EXISTS bbs_file;
DROP TABLE IF EXISTS bbs_document;

CREATE TABLE bbs_document (
    `id`            INT             NOT NULL AUTO_INCREMENT,
    `member_id`     INT             NULL,
    `writer_name`   VARCHAR(50)     NOT NULL,
    `writer_pw`     VARCHAR(150)    NOT NULL,
    `email`         VARCHAR(150)    NOT NULL,
    `subject`       VARCHAR(255)    NOT NULL,
    `content`       TEXT            NOT NULL,
    `ip_address`    VARCHAR(20)     NOT NULL,
    `hit`           INT             NOT NULL,
    `reg_date`      DATETIME        NOT NULL,
    `edit_date`     DATETIME        NOT NULL,
    primary key (`id`),
    foreign key (`member_id`) references `member` (`id`) 
) ENGINE=InnoDB DEFAULT CHARSET `utf8`;

CREATE TABLE bbs_file (
    `id`                INT             NOT NULL AUTO_INCREMENT,
    `bbs_document_id`   INT             NOT NULL,
    `file_dir`          VARCHAR(255)    NOT NULL,
    `file_name`         VARCHAR(255)    NOT NULL,
    `file_size`         INT             NOT NULL,
    `file_type`         VARCHAR(50)     NOT NULL,
    `orgin_name`        VARCHAR(255)    NOT NULL,
    `reg_date`          DATETIME        NOT NULL,
    `edit_date`         DATETIME        NOT NULL,
    primary key (`id`),
    foreign key (`bbs_document_id`) references `bbs_document` (`id`) 
) ENGINE=InnoDB DEFAULT CHARSET `utf8`;

CREATE TABLE bbs_comment (
    `id`               INT             NOT NULL AUTO_INCREMENT,
    `bbs_document_id`  INT             NOT NULL,
    `member_id`        INT             NULL,
    `writer_name`      VARCHAR(50)     NOT NULL,
    `writer_pw`        VARCHAR(150)    NOT NULL,
    `email`            VARCHAR(150)    NOT NULL,
    `content`          TEXT            NOT NULL,
    `ip_address`       VARCHAR(20)     NOT NULL,
    `reg_date`         DATETIME        NOT NULL,
    `edit_date`        DATETIME        NOT NULL,
    primary key (`id`),
    foreign key (`bbs_document_id`) references `bbs_document` (`id`),
    foreign key (`member_id`) references `member` (`id`) 
) ENGINE=InnoDB DEFAULT CHARSET `utf8`;
