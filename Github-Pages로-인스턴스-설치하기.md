# Github 계정 만들기
1. [https://github.com/signup](https://github.com/signup)을 방문하고, 다음과 같이 정보를 입력합니다.
* 여러분이 생성하는 우흥! 인스턴스의 URI는 `[입력하신 Username].github.io`로 설정됩니다.
* 전자 메일 주소는 반드시 실존하는 주소로 설정하세요. 인증 메일이 발송됩니다.
<img width="640" alt="1단계" src="https://github.com/UheungProject/UheungProject.github.io/assets/161397402/ff2dd670-ea1e-415d-ab76-d87d5dcbeec8">

2. 다음 사진과 같이 CAPTCHA 인증을 수행하고, `제출하십시오` 또는 `Submit` 단추를 누른 후, `Create Account`를 눌러 계정을 만듭니다.
<img width="640" alt="2단계" src="https://github.com/UheungProject/UheungProject.github.io/assets/161397402/09385fea-b90d-4f0c-aa7f-5d1973c5bb09">

3. 메일함으로 전송된 8자리 인증 코드를 입력합니다.
<img width="640" alt="s3" src="https://github.com/UheungProject/UheungProject.github.io/assets/161397402/89fa0acd-53e2-4918-be18-c70eec21e554">

4. 하단부 중앙에 위치한 `Skip personalization`을 누릅니다.
<img width="640" alt="s4" src="https://github.com/UheungProject/UheungProject.github.io/assets/161397402/fdf54d85-386e-4334-8d59-a5f37b882fb2">

# 레포지토리 포크하기
5. [https://github.com/UheungProject/UheungProject.github.io/fork](https://github.com/UheungProject/UheungProject.github.io/fork)를 방문한 후, 다음 사진과 같이 `Repository Name`에 `[Username].github.io`를 입력합니다.
<img width="640" alt="s5" src="https://github.com/UheungProject/UheungProject.github.io/assets/161397402/0e13a180-72c3-4887-9933-81a7ea2e2dfc">

예를 들어, 위 사진처럼 `Yu-sik`이라는 닉네임으로 가입했다면 `Yu-sik.github.io`를 입력합니다. 나중에 이 주소로 우흥! 인스턴스를 사용하실 수 있습니다.

6. 하단에 있는 Create Fork 단추를 누릅니다.

# 우흥! 인스턴스 사용자 지정하기

7. 다음 화면에서 `docs/`를 누르고, `index.html`을 누릅니다.
<img width="640" alt="s6" src="https://github.com/UheungProject/UheungProject.github.io/assets/161397402/d38fe5c6-e106-46a8-9c91-1c5a466e13ce">

8. 우측 연필 모양의 `Edit this file` 단추를 누릅니다. 
<img width="640" alt="s7" src="https://github.com/UheungProject/UheungProject.github.io/assets/161397402/5353d39f-4b52-4e04-9829-c311cc996693">

9. 편집기 창에서 다음과 같이 파일을 수정합니다.
<img width="640" alt="s9" src="https://github.com/UheungProject/UheungProject.github.io/assets/161397402/f1fead99-b2fc-4111-ac9e-2adee5327da7">

* 8번째 줄과 61번째 줄에는 우흥! 인스턴스의 이름을 입력합니다.
* 24번째 줄의 prefix 값을 변경합니다. prefix는 인코딩된 값을 구분하기 위해 추가되는 값입니다. 예를 들어, prefix를 `EXAMPLE:)`로 설정했다면 모든 인코딩된 결과값 앞에 `EXAMPLE:)`이 추가됩니다.
* 27번째 줄에는 도움말 단추를 눌렀을 때 이동할 URI를 입력합니다. 그대로 두시거나 `https://google.com`과 같이 변경할 URI를 입력합니다.
* 35번째 줄부터 49번째 줄 사이에 있는 JSON 오브젝트는 base64 매핑 설정입니다. 예를 들어 `{ ... 'A': '가', 'B': '나', ... }`를 `{ ... 'A': '한', 'B': '국', ... }`으로 변경한다면 '가'(A의 기본 대치)와 '나'(B의 기본 대치) 대신 '한' '국'이 표시됩니다. **모든 입력값은 고유한 값이어야 하며, 반드시 한글자로 입력하셔야 합니다. (한글, 로마자 무관)**
  * 그대로 두셔도 기능상 문제는 없으나 추후 본 프로젝트도 SEO 수집 대상에 포함될 수 있다는 것을 감안한다면 변경하시는 것을 권장합니다.

10. 9단계를 마치셨다면 상단의 `Commit Changes...`를 누르고, 이후 나타나는 창에서 `Commit Changes`를 한번 더 누릅니다.

# Github Pages 활성화하기
11. 상단 메뉴의 `Settings`를 누르면 나타나는 페이지에서 좌측 메뉴에 있는 `Pages` 단추를 누릅니다.
<img width="640" alt="s10" src="https://github.com/UheungProject/UheungProject.github.io/assets/161397402/dc485866-d8b6-45a2-8059-9db1088a02ed">

12. Branch 설정을 다음 사진과 같이 변경합니다.
<img width="640" alt="s11" src="https://github.com/UheungProject/UheungProject.github.io/assets/161397402/93270afa-6143-4553-8a65-f1fdeea37036">

* Branch는 `none`에서 `main`으로 변경합니다.
* 디렉토리는 `/`에서 `/docs/`로 변경합니다.

13. 12단계를 마치셨다면 Save를 누릅니다. 약 1분 후 `https://[설정한 Username].github.io`를 방문하면 자신만의 `우흥!` 인스턴스를 이용하실 수 있습니다.


# 설치 이후
## Placeholder 변경하기
다음과 같이 표시되는 Placeholder를 변경하고 싶으시다면 7~8단계를 반복하여 편집기 창을 연 후, 70번째 줄과 80번째 줄에 있는 `placeholder="Placeholder"`값을 적절히 수정해 주세요.

<img width="471" alt="s12" src="https://github.com/UheungProject/UheungProject.github.io/assets/161397402/5e29e754-d6aa-409c-9541-64e5e176003f">