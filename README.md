<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>말랑이 위험성 자가진단</title>
  <style>
    body { font-family: sans-serif; background: #f6f7f9; margin: 0; padding: 20px; color: #191f28; }
    .box { max-width: 520px; margin: 0 auto; background: #fff; border-radius: 16px; padding: 22px; box-shadow: 0 4px 16px rgba(0,0,0,.06); }
    h1 { font-size: 22px; margin: 0 0 8px; }
    p { font-size: 14px; line-height: 1.5; color: #4e5968; }
    .item { display: flex; gap: 10px; align-items: flex-start; padding: 12px 0; border-bottom: 1px solid #f0f2f5; font-size: 15px; }
    input[type="checkbox"] { width: 18px; height: 18px; margin-top: 2px; }
    button { width: 100%; margin-top: 16px; padding: 14px; border: 0; border-radius: 12px; background: #191f28; color: #fff; font-size: 16px; font-weight: 700; cursor: pointer; }
    .sub { background: #eef1f5; color: #191f28; margin-top: 8px; }
    .result { margin-top: 18px; padding: 16px; border-radius: 12px; background: #f6f7f9; display: none; }
    .high { background: #fff0f0; color: #b42318; }
    .mid { background: #fff8e6; color: #9a5b00; }
    .low { background: #eefaf2; color: #166534; }
    .note { margin-top: 14px; font-size: 12px; color: #6b7684; }
  </style>
</head>
<body>
  <div class="box">
    <h1>말랑이 위험성 자가진단</h1>
    <p>해당되는 걸 고르고 결과를 확인하세요.</p>

    <label class="item"><input type="checkbox" id="heat"> 전자레인지에 데우거나 데울 생각이다</label>
    <label class="item"><input type="checkbox" id="leak"> 표면이 찢어졌거나 속 내용물이 샌다</label>
    <label class="item"><input type="checkbox" id="kc"> 어린이용인데 KC 마크·연령·제조정보가 없다</label>
    <label class="item"><input type="checkbox" id="age14"> 포장에 '14세 이상'이라고 적혀 있다</label>
    <label class="item"><input type="checkbox" id="smell"> 환기해도 강한 화학 냄새가 계속 난다</label>
    <label class="item"><input type="checkbox" id="food"> 음식 모양이라 어린아이가 입에 넣을 수 있다</label>

    <button onclick="check()">결과 보기</button>
    <button class="sub" onclick="copyLink()">사이트 주소 복사</button>

    <div id="result" class="result"></div>
    <p class="note">외관·사용습관 점검용입니다. 가소제·붕소·중금속 같은 성분은 눈이나 냄새로 알 수 없습니다. 리콜 여부는 제품안전정보센터(safetykorea.kr)에서 확인하세요.</p>
  </div>

  <script>
    function check() {
      const heat = document.getElementById('heat').checked;
      const leak = document.getElementById('leak').checked;
      const ids = ['kc', 'age14', 'smell', 'food'];
      const score = ids.filter(id => document.getElementById(id).checked).length;
      const el = document.getElementById('result');
      el.style.display = 'block';

      if (heat || leak) {
        el.className = 'result high';
        el.innerHTML = '<strong>바로 사용 중단</strong><p>전자레인지 가열은 파열·화상 위험이 크고, 내용물이 새면 피부·입 접촉을 피하고 버리는 편이 안전합니다.</p>';
        return;
      }
      if (score >= 2) {
        el.className = 'result mid';
        el.innerHTML = '<strong>주의 필요</strong><p>표시 누락이나 냄새·오인 섭취 위험이 겹쳤습니다. 어린아이 손이 닿지 않게 두고 구매처·리콜 여부를 확인하세요.</p>';
        return;
      }
      el.className = 'result low';
      el.innerHTML = '<strong>큰 이상 신호 없음</strong><p>당장 보이는 위험 신호는 적지만, 안전하다는 뜻은 아닙니다. 찢어지거나 냄새가 심해지면 멈추세요.</p>';
    }

    function copyLink() {
      navigator.clipboard.writeText(location.href)
        .then(() => alert('주소를 복사했어요.'))
        .catch(() => alert('주소창에서 직접 복사해 주세요.'));
    }
  </script>
</body>
</html>
