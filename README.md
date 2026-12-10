# 리나랑 메신저 (깃허브 버전)

## 올리는 방법
1. GitHub에서 새 저장소를 만든다.
2. 이 폴더의 `index.html`을 올린다.
3. 저장해둔 `rina-album.zip`을 풀어서 나온 `album` 폴더(사진들 + album.json)를 그대로 같이 올린다.
   최종 구조:
   index.html
   album/album.json
   album/사진파일들.jpg
4. 저장소 Settings → Pages → Branch를 `main` / `(root)`로 두고 Save.
5. 몇 분 뒤 나오는 주소로 접속 → 오른쪽 위 "설정"에서 Anthropic API 키를 넣고 저장.

## 주의
- API 키는 절대 코드나 저장소에 넣지 말 것. 페이지의 설정 칸에만 넣는다 (그 브라우저에만 저장됨).
- 무료 계정에서 Pages를 쓰려면 저장소가 공개여야 해서, 올린 사진도 주소를 아는 사람은 볼 수 있다.
- 대화 기록과 프사는 기기마다 따로 저장된다.

## album.json 형식
[
  { "file": "사진이름.jpg", "caption": "모니터 앞에서 한펜 안고 찍은 리나 셀카" }
]
