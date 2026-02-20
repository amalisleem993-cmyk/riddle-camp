<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <title>لغز المخيم الكشفي</title>
  <style>
    body { font-family: Arial, sans-serif; background-color: #f0f8ff; padding: 20px; text-align: center; }
    h1 { color: darkblue; }
    .riddle { background-color: #ffffff; border: 2px solid #4CAF50; border-radius: 10px; padding: 20px; margin: 20px auto; width: 80%; }
    .answer { margin-top: 15px; font-size: 1.3em; color: darkgreen; display: none; }
  </style>
</head>
<body>

  <h1>لغز المخيم الكشفي 🏕️</h1>
  <div class="riddle">
    <p>أنا صامت لكن أتحدث، أترك رسائل لمن يفهم الرموز، أربط بين أشياء وأجعلها ثابتة، وأحياناً أضيء الطريق وأدفئ المخيم، أحتاج ذكاءً وحذرًا معاً، فمن أنا؟</p>
    <div id="answer" class="answer">المخيم الكشفي 🏕️</div>
  </div>

  <script>
    // ضع هنا تاريخ آخر يوم من رمضان
    const revealDate = new Date('2026-04-21T00:00:00'); // مثال: 21 أبريل 2026
    const now = new Date();

    if (now >= revealDate) {
      document.getElementById('answer').style.display = 'block';
    }
  </script>

</body>
</html>
