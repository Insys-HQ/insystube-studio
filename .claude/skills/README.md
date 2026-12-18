# InsysTube 자동화 에이전트 스킬 v1.0

이 저장소를 Claude Code로 열면 아래 스킬이 자동으로 로드됩니다. (인시스 AI혁신 연구개발실 · 2026-12-18)

| 스킬 | 용도 | 출처 · 라이선스 |
|---|---|---|
| claude-youtube | 유튜브 기획·SEO·대본·후킹·썸네일·쇼츠·메타데이터 (`/youtube seo` 등 14개 명령) | github.com/AgriciDaniel/claude-youtube · MIT |
| ffmpeg-usage | 영상·음성 변환, 합치기, 자막 입히기, 압축, 플랫폼별 최적화 | github.com/ychoi-kr/claude-ffmpeg-skill · MIT |
| webapp-testing | Playwright로 웹앱 버튼·콘솔 자동 테스트 | github.com/anthropics/skills · Apache-2.0 |
| frontend-design | 세련된 웹 UI 디자인 | github.com/anthropics/skills · Apache-2.0 |

## PC에 필요한 프로그램 (Windows, 한 번만)
```
winget install Gyan.FFmpeg
pip install edge-tts yt-dlp playwright
python -m playwright install chromium
```
- edge-tts: 무료 한국어 TTS (예: `edge-tts --voice ko-KR-SunHiNeural --text "안녕하세요" --write-media hi.mp3`)
- Google Cloud TTS(유료·고품질)는 tube.html 웹앱에서 사용합니다.
