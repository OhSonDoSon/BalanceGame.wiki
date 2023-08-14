## ERD

![스크린샷 2023-08-14 오후 3 16 43](https://github.com/OhSonDoSon/BalanceGame/assets/50348496/117844bb-4f70-4321-872d-1e632c573792)

## DDL

```mysql

CREATE TABLE `member` (
	`member_id`	bigint	NOT NULL AUTO_INCREMENT COMMENT '회원 고유번호',
	`email`	varchar(50)	NOT NULL	COMMENT '회원 이메일',
	`password`	varchar(30)	NOT NULL	COMMENT '회원 비밀번호',
	`type`	varchar(15)	NOT NULL	COMMENT '회원가입 경로',
    primary key(`member_id`)
);

CREATE TABLE `vote` (
	`vote_id`	bigint	NOT NULL AUTO_INCREMENT COMMENT '투표 아이디',
	`member_id`	bigint	NOT NULL	COMMENT '회원 고유번호',
	`title`	varchar(300) NOT NULL	COMMENT '투표 제목',
	`left_content` varchar(100) NOT NULL	COMMENT '왼쪽 내용',
	`left_count`	int	NOT NULL	DEFAULT 0	COMMENT '왼쪽 투표수',
	`right_content` varchar(100) NOT NULL	COMMENT '오른쪽 내용',
	`right_count`	int	NOT NULL DEFAULT 0	COMMENT '오른쪽 투표수',
	`reg_dt`	date	NULL	COMMENT '생성날짜',
    primary key(`vote_id`)
);

CREATE TABLE `choice` (
	`choice_id`	bigint	NOT NULL AUTO_INCREMENT COMMENT '선택 아이디',
	`vote_id`	bigint	NOT NULL COMMENT '투표 아이디',
	`member_id`	bigint	NOT NULL	COMMENT '투표 참여 회원 고유번호',
	`choice_value`	varchar(10)	NOT NULL	COMMENT '선택 값',
    primary key(`choice_id`)
);

ALTER TABLE `vote` ADD CONSTRAINT `FK_member_TO_vote_1` FOREIGN KEY (
	`member_id`
)
REFERENCES `member` (
	`member_id`
);

ALTER TABLE `choice` ADD CONSTRAINT `FK_vote_TO_choice_1` FOREIGN KEY (
	`vote_id`
)
REFERENCES `vote` (
	`vote_id`
);

ALTER TABLE `choice` ADD CONSTRAINT `FK_member_TO_choice_1` FOREIGN KEY (
	`member_id`
)
REFERENCES `member` (
	`member_id`
);

```