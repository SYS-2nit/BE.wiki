intelliJ에 .env 파일 등록하기

1. **아래 사진처럼 루트 폴더 바로 아래에 .env 파일을 생성합니다.**
<img width="400" height="250" alt="Untitled" src="https://github.com/user-attachments/assets/77bda063-8725-4dd3-883f-fb915e2cebc1" />

.env 파일에 아래 코드를 그대로 복붙 해주세요.

```java
DB_URL=jdbc:mysql://localhost:3306/iitp
DB_USERNAME=admin
DB_PASSWORD=1234
```

1. **envfile 플러그인을 설치해주세요.**

.env 파일을 만들면 플러그인을 설치하라고 뜹니다.
<img width="700" height="126" alt="Untitled (1)" src="https://github.com/user-attachments/assets/8331d9e3-9e9f-41d8-b940-620ed1d6532d" />

<img width="700" height="576" alt="Untitled (2)" src="https://github.com/user-attachments/assets/c0382d8a-2ec9-47c7-8ff9-2e149be55bfc" />



설치를 하면 restart하라고 하단에 알림이 뜹니다. restart 해주세요!

1. **.env 파일을 Run할 때 사용하도록 등록합니다.**

상단 메뉴에서 Run - Edit Configurations를 누릅니다.
<img width="1000" height="300" alt="Untitled (3)" src="https://github.com/user-attachments/assets/523cbf71-2f94-4be2-a98e-f3c81966e7fa" />


저희가 만든 .env 파일을 등록하고 OK 합니다.
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/23d59d6a-8ba1-441d-a42f-be1b4a134015" />

<img width="550" height="450" alt="image (1)" src="https://github.com/user-attachments/assets/37d4322d-36b6-4aaf-9980-866a37d8ccd2" />


