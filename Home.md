# [DailyPosts](https://yuminnk-devlog.vercel.app/github-actions%E6%B4%BB%E7%94%A8%E8%87%AA%E5%88%86%E5%A0%B1%E5%91%8A)

DailyPosts는 Github Actions를 활용하여 개인 기술 블로그에 있는 포스트를 매일 3개씩 랜덤으로 골라 Github의 README.md를 업데이트해주는 프로젝트입니다.

## 기능
- 매일 3개의 블로그 포스트를 랜덤으로 선정
- 선정된 블로그 포스트를 Github의 README.md에 업데이트

## 사용 방법
1. `.github/workflows/get_post.yml`를 본인의 저장소에 추가합니다.
2. `blog_posts_scraper.py`와 `update_readme.py`를 본인의 저장소에 추가합니다.
3. `README_template.md`를 통해 README.md를 작성합니다.
4. Github Actions를 활성화하고, 매일 스케줄이 실행되도록 설정합니다.

## 코드 설명

### .github/workflows/get_post.yml
- 매일 15시(UTC)에 실행되도록 스케줄이 설정되어 있습니다.
- 먼저, Python을 설치하고, Git 설정을 합니다.
- `actions/checkout@v2`를 사용하여 저장소를 체크아웃합니다.
- 필요한 의존성을 설치하고, `blog_posts_scraper.py`를 실행하여 블로그 포스트를 스크래핑합니다.
- 스크래핑한 데이터를 바탕으로 `update_readme.py`를 실행하여 README.md를 업데이트합니다.

### blog_posts_scraper.py
- 블로그 URL과 CSS Selector를 환경 변수로부터 가져옵니다.
- BeautifulSoup을 사용하여 해당 URL에서 포스트를 스크래핑합니다.
- 스크래핑한 포스트 중에서 랜덤하게 3개를 선택하여 JSON 파일로 저장합니다.

### update_readme.py
- 저장된 JSON 파일을 불러와서 README.md를 업데이트합니다.
- 포스트의 제목을 클릭하면 해당 포스트로 이동할 수 있도록 링크를 설정합니다.

### README_template.md
- README.md의 템플릿 파일입니다.
- `{posts}` 부분이 `update_readme.py`에 의해 랜덤하게 선택된 포스트로 대체됩니다.

## 주의 사항
- 블로그의 구조나 CSS Selector가 변경될 경우, 스크래핑이 정상적으로 작동하지 않을 수 있습니다.
- 스크래핑 대상이 되는 블로그의 주소와 CSS Selector는 환경 변수를 통해 설정해야 합니다.

## 기여
- 이슈 제출, 풀 리퀘스트 등을 통해 기여를 환영합니다.