
# Before(로컬 환경에서 크롤링 실패)

  - ## 구글 트렌드, 유튜브, 네이버 블로그 데이터 수집을 위해 Python + Selenium + ChromeDriver 사용

    - ### 헤드리스 환경 문제

      - 서버(리눅스 VM)에서 GUI가 없는 환경이라 크롬 브라우저 실행 불가

    - ### 봇 탐지 차단

      - 구글/네이버에서 Selenium 기본 User-Agent로 접근 시 “자동화 감지됨” 페이지가 뜨거나 결과를 반환하지 않음

    - ### ChromeDriver 버전 불일치

      - 로컬과 서버 환경에서 크롬/크롬드라이버 버전이 맞지 않아 실행 실패

      ```yaml
      selenium.common.exceptions.SessionNotCreatedException: 
      Message: session not created: This version of ChromeDriver only supports Chrome version 119
      Current browser version is 120.0.6099.71 with binary path /usr/bin/google-chrome
      ```


<br>

# After(Headless + 버전 관리 + 탐지 완화 적용)

  - ## 헤드리스 환경 문제 해결
    - ### Options() 설정에 headless 모드와 기본 환경 설정 추가
       ```python
       options = Options()
       options.add_argument("--headless=new")
       options.add_argument("--disable-gpu")
       options.add_argument("--no-sandbox")
       options.add_argument("--window-size=1920x1080")
       options.add_argument("--disable-blink-features=AutomationControlled")
       driver = webdriver.Chrome(options=options)
       ```
<br>

  - ## 봇 탐지 차단 완화
    - ### --disable-blink-features=AutomationControlled 옵션을 통해 봇 탐지 완화

<br>

  - ## ChromeDriver 버전 불일치 해결
    - ### chromedriver-autoinstaller를 사용해서 실행 시점에 맞는 드라이버를 자동 설치하도록 함
         ```bash
         pip install chromedriver-autoinstaller
         ```

         ```python
         import chromedriver_autoinstaller
         chromedriver_autoinstaller.install()
         ```
<br>

  - ## 네이버 블로그 검색
     - 네이버 블로그는 정적 HTML로 충분했기 때문에 속도와 리소스 절약을 위해 requests + BeautifulSoup로 구현
       ```python
          headers = {"User-Agent": "Mozilla/5.0 ...", "Accept-Language": "ko-KR,ko;q=0.9"}
          resp = requests.get(search_url, headers=headers, timeout=10)
          resp.raise_for_status()
          soup = BeautifulSoup(resp.text, "lxml")

          for a in soup.select("a.api_txt_lines.total_tit"):
              title = a.get_text(strip=True)
              href = a.get("href")

          for a in soup.select("a.sh_blog_title, a.title_link"):
       ```

   



