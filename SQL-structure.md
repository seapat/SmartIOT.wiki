## login data

- IP: 5.189.168.22
- user-name: smartiot
- password: P9}%2xnuEheDdyR[pAXC].&Q{oz?8gAbk6qucx8CNm$2prxmeNUMtXpQc4Uo682]

## Diagram

![sql](graphics/SQL/smartiot_test_db.png)

## SQL code

only contains table definitions themselves, no data

```sql

DROP TABLE IF EXISTS `device`;
CREATE TABLE `device`
(
    `id`          int(11) unsigned NOT NULL AUTO_INCREMENT,
    `placeholder` text DEFAULT NULL,
    `location`    text DEFAULT NULL,
    `name`        text DEFAULT NULL,
    PRIMARY KEY (`id`)
) ENGINE = InnoDB
  DEFAULT CHARSET = latin1;


DROP TABLE IF EXISTS `ownership`;
CREATE TABLE `ownership`
(
    `id`     int(11) unsigned NOT NULL AUTO_INCREMENT,
    `device` int(11) unsigned NOT NULL,
    `user`   int(11) unsigned NOT NULL,
    PRIMARY KEY (`id`),
    KEY `device` (`device`),
    KEY `user` (`user`),
    CONSTRAINT `ownership_user_id` FOREIGN KEY (`user`) REFERENCES user (`id`),
    CONSTRAINT `ownership_device_id` FOREIGN KEY (`device`) REFERENCES `device` (`id`)
) ENGINE = InnoDB
  DEFAULT CHARSET = latin1;

DROP TABLE IF EXISTS `measurement`;
CREATE TABLE `measurement`
(
    `id`        int(11) unsigned NOT NULL AUTO_INCREMENT,
    `timestamp` int(11) unsigned NOT NULL,
    `device`    int(11) unsigned NOT NULL,
    `co2`       double DEFAULT NULL,
    `temp`      double DEFAULT NULL,
    `pressure`  double DEFAULT NULL,
    `humidity`  double DEFAULT NULL,
    PRIMARY KEY (`id`),
    KEY `device` (`device`),
    CONSTRAINT measurement_min_data CHECK (COALESCE(co2, temp, pressure, humidity) IS NOT NULL),
    CONSTRAINT `measurement_device_id` FOREIGN KEY (`device`) REFERENCES `device` (`id`),
        Key (`timestamp`),
    CONSTRAINT `measurement_timestamp_id` FOREIGN KEY (`timestamp`) REFERENCES timestamp (`id`)
) ENGINE = InnoDB
  DEFAULT CHARSET = latin1;

DROP TABLE IF EXISTS session;
CREATE TABLE session
(
    `id`        int(11) unsigned   NOT NULL AUTO_INCREMENT,
    `timestamp` int(11) unsigned   NOT NULL,
    `user`      int(11) unsigned   NOT NULL,
    `hash`      VARCHAR(64) UNIQUE NOT NULL,
    PRIMARY KEY (`id`),
    KEY `user_id` (`user`),
    Key (`timestamp`),
    CONSTRAINT `session_timestamp_id` FOREIGN KEY (`timestamp`) REFERENCES timestamp (`id`),
    CONSTRAINT `session_user_id` FOREIGN KEY (`user`) REFERENCES user (`id`)
) ENGINE = InnoDB
  DEFAULT CHARSET = latin1;


DROP TABLE IF EXISTS timestamp;
CREATE TABLE timestamp
(
    `id`        int(11) unsigned NOT NULL AUTO_INCREMENT,
    `timestamp` int(11) unsigned UNIQUE NOT NULL,
    PRIMARY KEY (`id`)
) ENGINE = InnoDB
  DEFAULT CHARSET = latin1;

DROP TABLE IF EXISTS user;
CREATE TABLE user
(
    `id`       int(11) unsigned NOT NULL AUTO_INCREMENT,
    `username` text,
    `password` VARCHAR(64),
    `creation` int(11) unsigned NOT NULL,
    `location` text DEFAULT NULL,
    `birthday` DATE DEFAULT NULL,
    PRIMARY KEY (`id`),
    Key (`creation`),
    CONSTRAINT `user_creation_id` FOREIGN KEY (`creation`) REFERENCES timestamp (`id`)
) ENGINE = InnoDB
  DEFAULT CHARSET = latin1;
