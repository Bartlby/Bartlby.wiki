# Upgrade

if you are using version 1.2.2 (Druid) and want to upgrade to the
current version 1.2.3 (Cerebrum)

you have to update bartlby-core,bartlby-php, bartlby-agent and for
sure the bartlby-ui

by just do the normal
[installation steps](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/doku.php?id=start "start")





backup your /usr/local/bartlby/etc/bartlby.cfg just in case
you also have to upgrade your mysql db:

    mysql -u USER --password=PASS 
    use BARTLBY_DB
    ALTER TABLE `workers` ADD `escalation_minutes` INT NOT NULL DEFAULT '2', ADD `escalation_limit` INT NOT NULL DEFAULT '50';
    ALTER TABLE `services` ADD `flap_seconds` INT NOT NULL DEFAULT '120';
    quit



