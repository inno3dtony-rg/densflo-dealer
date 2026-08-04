<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>INNO3D Densflo — 안내 센터</title>
<meta name="description" content="Densflo 안내 자료, 소개 영상, 퀵 가이드, 임상 케이스 영상을 한곳에서.">
<meta name="robots" content="noindex">
<link rel="preconnect" href="https://cdn.jsdelivr.net">
<link href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.css" rel="stylesheet">

<!-- ══════════════════════════════════════════════════════════════
     ✏️ 수정 가이드 (이 파일에서 바꿀 곳은 딱 3종류입니다)
     1) 링크 주소  : 아래 HTML에서  href="..."  부분만 교체
     2) 문구       : <!-- ✏️ --​> 표시가 붙은 줄의 한글만 교체
     3) 색상       : 바로 아래 :root 의 색상 코드만 교체
     ══════════════════════════════════════════════════════════════ -->
<style>
  :root{
    /* ✏️ 브랜드 색상 — 여기만 바꾸면 전체 색이 바뀝니다 */
    --brand:#0078D8;          /* 포인트 블루 */
    --brand-light:#4DA6F0;    /* 밝은 블루 (강조 텍스트) */
    --bg-top:#0A1626;         /* 그라데이션 시작 (짙은 네이비) */
    --bg-mid:#0E2A4A;         /* 그라데이션 중간 */
    --bg-end:#0B4E8F;         /* 그라데이션 끝 (브랜드 블루 계열) */
    --text:#FFFFFF;           /* 본문 글자 */
    --text-sub:#C7D6E8;       /* 보조 글자 (밝은 블루그레이) */
    --card:rgba(255,255,255,.07);      /* 버튼 카드 배경 */
    --card-line:rgba(255,255,255,.16); /* 버튼 카드 테두리 */
  }
  *{margin:0;padding:0;box-sizing:border-box}
  body{
    font-family:'Pretendard',-apple-system,'Apple SD Gothic Neo','Malgun Gothic',sans-serif;
    color:var(--text); line-height:1.6; -webkit-font-smoothing:antialiased;
    min-height:100vh;
    background:
      radial-gradient(900px 500px at 85% -10%, rgba(0,120,216,.35), transparent 60%),
      radial-gradient(700px 500px at -10% 110%, rgba(77,166,240,.22), transparent 55%),
      linear-gradient(165deg, var(--bg-top) 0%, var(--bg-mid) 55%, var(--bg-end) 100%);
    background-attachment:fixed;
  }
  .wrap{max-width:640px;margin:0 auto;padding:0 20px}

  header{padding:52px 0 6px;text-align:center}
  .logo{font-weight:800;font-size:24px;letter-spacing:-.5px}
  .logo b{color:var(--brand-light)}
  h1{font-size:clamp(25px,6vw,36px);font-weight:800;letter-spacing:-.8px;line-height:1.28;margin:22px 0 10px;
     text-shadow:0 2px 14px rgba(0,0,0,.25)}
  h1 span{color:var(--brand-light)}
  .sub{color:var(--text-sub);font-size:14.5px}

  .menu{padding:30px 0 4px;display:grid;gap:12px}
  .btn{display:flex;align-items:center;gap:15px;
       background:var(--card);border:1px solid var(--card-line);border-radius:15px;
       padding:18px 20px;text-decoration:none;color:var(--text);
       backdrop-filter:blur(6px);transition:.15s;
       box-shadow:0 4px 18px rgba(0,0,0,.18)}
  .btn:hover{transform:translateY(-2px);border-color:var(--brand-light);background:rgba(255,255,255,.11)}
  .btn .ic{flex:0 0 44px;height:44px;border-radius:12px;background:var(--brand);
           display:flex;align-items:center;justify-content:center;font-size:20px;
           box-shadow:0 3px 10px rgba(0,120,216,.4)}
  .btn .tt{font-weight:800;font-size:16.5px}
  .btn .dd{color:var(--text-sub);font-size:12px;margin-top:1px}
  .btn .arrow{margin-left:auto;color:var(--text-sub);font-size:18px}

  .minor{text-align:center;padding:14px 0 4px}
  .minor a{color:var(--text-sub);font-size:13px;text-decoration:underline;text-underline-offset:3px}
  .minor a:hover{color:#fff}

  .contact{margin:26px 0 0;text-align:center;
           background:rgba(0,0,0,.22);border:1px solid var(--card-line);border-radius:15px;padding:18px 20px}
  .contact p{font-size:14.5px}
  .contact a{color:var(--brand-light);text-decoration:none;font-weight:800}
  .contact small{display:block;margin-top:6px;color:var(--text-sub);font-size:12px}

  footer{padding:26px 0 42px;text-align:center;color:rgba(255,255,255,.45);font-size:11px;line-height:1.7}
  footer a{color:rgba(255,255,255,.55)}
</style>
</head>
<body>
<div class="wrap">

  <header>
    <div class="logo">INNO<b>3D</b></div>
    <!-- ✏️ 메인 문구 -->
    <h1>스캔부터 환자상담까지,<br><span>Densflo</span></h1>
    <!-- ✏️ 서브 문구 -->
    <p class="sub">환자의 상담을 완성하는 디지털 솔루션, 구강스캐너 Densflo</p>
  </header>

  <nav class="menu">

    <!-- ✏️ 버튼 1 : 안내 자료 (구글 드라이브) -->
    <a class="btn" href="https://drive.google.com/file/d/1vLh4YE7QT4QuZhRQiSadHnskNPnJusv-/view?usp=sharing" target="_blank">
      <div class="ic">📘</div>
      <div><div class="tt">안내 자료 보기</div>
      <div class="dd">Densflo가 처음이라면 — 제품 · 인증 · 사용 안내 (PDF)</div></div>
      <div class="arrow">›</div>
    </a>

    <!-- ✏️ 버튼 2 : 소개 영상 (유튜브 주소 교체 가능) -->
    <a class="btn" href="https://youtu.be/JdnfZOu_og8" target="_blank">
      <div class="ic">▶</div>
      <div><div class="tt">소개 영상 보기</div>
      <div class="dd">Densflo Scan &amp; Codi 실사용 영상 (YouTube)</div></div>
      <div class="arrow">›</div>
    </a>

    <!-- ✏️ 버튼 3 : 퀵 가이드 영상 -->
    <a class="btn" href="https://youtu.be/LTx8i4EGsfs" target="_blank">
      <div class="ic">🎬</div>
      <div><div class="tt">퀵 가이드 영상</div>
      <div class="dd">설치 후 바로 따라 하는 사용법 (YouTube)</div></div>
      <div class="arrow">›</div>
    </a>

    <!-- ✏️ 버튼 4 : 임상 케이스 영상 -->
    <a class="btn" href="https://youtu.be/-GWteCeMVII" target="_blank">
      <div class="ic">🦷</div>
      <div><div class="tt">임상 케이스 영상</div>
      <div class="dd">실제 임상에서의 스캔 · 보철 케이스 (YouTube)</div></div>
      <div class="arrow">›</div>
    </a>

  </nav>

  <!-- ✏️ 보조 링크 : 필요 없으면 이 3줄 삭제 -->
  <div class="minor">
    <a href="https://drive.google.com/file/d/1uWgtPSKFgJeyBXQd2QlzymBvtVeT-zrH/view?usp=sharing" target="_blank">리플렛 (PDF) 내려받기</a>
  </div>

  <div class="contact">
    <!-- ✏️ 연락처 -->
    <p>데모 · 도입 상담&nbsp;&nbsp;☎ <a href="tel:0269520693">02-6952-0693</a>&nbsp;&nbsp;✉ <a href="mailto:sales@inno3d.co.kr">sales@inno3d.co.kr</a></p>
    <small>데모 시연 · 설치 · 교육은 이노쓰리디가 직접 방문해 도와드립니다</small>
  </div>

  <footer>
    ㈜이노쓰리디 · 서울특별시 금천구 가산디지털1로 225, 412호 · <a href="https://inno3dental.com">inno3dental.com</a><br>
    © INNO3D Co., Ltd.
  </footer>

</div>
</body>
</html>
