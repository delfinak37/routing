# routing

<img width="318" height="85" alt="изображение" src="https://github.com/user-attachments/assets/2e29819f-19d9-45f0-b95d-531c082e02d2" />

пинг роутера
<img width="586" height="297" alt="изображение" src="https://github.com/user-attachments/assets/7cd8a4d1-b09d-4d3f-9a70-2cdbf2b5ee31" />

настройка статического ip
<img width="552" height="284" alt="изображение" src="https://github.com/user-attachments/assets/0946f6be-d497-42c1-b90e-7e12a4336c72" />

<img width="735" height="149" alt="изображение" src="https://github.com/user-attachments/assets/c137b1c1-8cab-40da-a8de-a0a00bf35b23" />

проверка с роутера
<img width="551" height="169" alt="изображение" src="https://github.com/user-attachments/assets/525ccde6-9f0e-4289-a344-b08b2a0e1e60" />

##Samba

Установка, настройка самбы
<img width="486" height="478" alt="изображение" src="https://github.com/user-attachments/assets/c4f85633-7831-487c-90bd-4a22733f0bb7" />

добавление sambauser с паролем sambauser
<img width="725" height="351" alt="изображение" src="https://github.com/user-attachments/assets/f60d7de6-0511-4add-83b1-bc79fb8f56c0" />

проверка samba
<img width="747" height="416" alt="изображение" src="https://github.com/user-attachments/assets/b096ec24-fd0b-49dc-b4ec-ef1401061cb7" />

##FTP

установка и настройка фтп
<img width="493" height="316" alt="изображение" src="https://github.com/user-attachments/assets/f3a43443-fb1d-4cc6-aae7-4126a6f4a6eb" />

<img width="490" height="249" alt="изображение" src="https://github.com/user-attachments/assets/3a18db4e-966a-4357-9ec8-f47a572b952f" />

создание ftpuser с паролем ftpuser
<img width="607" height="382" alt="изображение" src="https://github.com/user-attachments/assets/4b4564a6-deba-414e-89e1-ddb0659955b6" />

##PostgreSQL

установка и настройка SQL
<img width="730" height="528" alt="изображение" src="https://github.com/user-attachments/assets/fb1ef92f-b56d-47d8-9f5c-c7ee36497484" />

Создание бд и таблиц
```sql
CREATE DATABASE AgroDB;
\c AgroDB;
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(50),
  role VARCHAR(50),
  personal_data TEXT
);
INSERT INTO users (username, role, personal_data) VALUES
('User1', 'employee', 'Data for employee 1'),
('User2', 'manager', 'Data for manager 2');

-- Создаём роли из ЛР1
CREATE ROLE buh_user LOGIN PASSWORD 'buh_pass123';
CREATE ROLE agro_user LOGIN PASSWORD 'agro_pass123';
CREATE ROLE backup_srv LOGIN PASSWORD 'backup_pass123';

-- Назначаем права
GRANT CONNECT ON DATABASE AgroDB TO buh_user, agro_user, backup_srv;
GRANT SELECT, INSERT ON ALL TABLES IN SCHEMA public TO buh_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO agro_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO backup_srv;
```
проверка настроек (вход)
<img width="724" height="153" alt="изображение" src="https://github.com/user-attachments/assets/a3030c6c-8463-4b13-af5b-1ac7635fbb31" />

##FreeIPA
установка настройка freeipa
<img width="725" height="147" alt="изображение" src="https://github.com/user-attachments/assets/b4065c34-96bb-4f0a-ae36-5ea4dc66504b" />

установка в докер
```cmd
sudo apt install docker.io docker-compose -y
sudo mkdir -p /var/lib/ipa-data
sudo docker run -d \
  --name freeipa-server \
  -h ipa.mydomain.local \
  --read-only \
  -v /var/lib/ipa-data:/data:Z \
  -p 80:80 -p 443:443 \
  -p 389:389 -p 636:636 \
  -p 88:88 -p 464:464 \
  -p 88:88/udp -p 464:464/udp \
  freeipa/freeipa-server:almalinux-10 \
  ipa-server-install -U \
  --realm=MYDOMAIN.LOCAL \
  --domain=mydomain.local \
  --ds-password="DirectoryManagerPass123" \
  --admin-password="AdminPass123" \
  --no-ntp \
  --no-host-dns
```

