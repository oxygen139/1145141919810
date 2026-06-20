<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>🎂 惊喜解锁</title>
<style>
  * { margin:0; padding:0; }
  body {
    background: #000;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: "PingFang SC", "Microsoft YaHei", sans-serif;
    flex-direction: column;
  }
  #login {
    text-align: center;
  }
  #login input {
    padding: 15px 25px;
    font-size: 1.5rem;
    border: 2px solid #fff;
    background: #222;
    color: #fff;
    border-radius: 8px;
    outline: none;
    width: 250px;
    text-align: center;
  }
  #login button {
    padding: 15px 30px;
    font-size: 1.5rem;
    background: #fff;
    color: #000;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    margin-top: 20px;
    font-weight: bold;
    transition: 0.3s;
  }
  #login button:hover {
    background: #ffaa00;
  }
  #message {
    font-size: 4rem;
    color: #fff;
    display: none;
    text-align: center;
    line-height: 1.5;
    letter-spacing: 6px;
    font-weight: bold;
    text-shadow: 0 0 20px rgba(255,255,255,0.1);
  }
  .red { 
    color: #ff0000; 
    font-weight: bold;
    text-shadow: 0 0 30px rgba(255,0,0,0.6);
  }
  #error {
    color: #ff4444;
    margin-top: 15px;
    font-size: 1.2rem;
    min-height: 30px;
  }
  /* 输入框占位符提示 */
  ::placeholder {
    color: #888;
    font-size: 1rem;
  }
</style>
</head>
<body>
<div id="login">
  <input type="password" id="pwd" placeholder="请输入神秘密码" autofocus>
  <br>
  <button onclick="checkPwd()"> 点击开启 ✨</button>
  <div id="error"></div>
</div>
<div id="message">关注<span class="red">塔菲</span>谢谢喵</div>

<script>
function checkPwd() {
  var inputField = document.getElementById('pwd');
  var p = inputField.value;
  var errorDiv = document.getElementById('error');
  
  if (p === '114514') {
    document.getElementById('login').style.display = 'none';
    document.getElementById('message').style.display = 'block';
    // 清空错误提示
    errorDiv.innerText = '';
  } else {
    errorDiv.innerText = '❌ 密码错误，再想想那个神秘数字！';
    // 输入错误后自动清空并重新聚焦
    inputField.value = '';
    inputField.focus();
  }
}

// 监听回车键（方便解锁）
document.getElementById('pwd').addEventListener('keypress', function(e) {
  if (e.key === 'Enter') {
    checkPwd();
  }
});

// 页面加载后自动聚焦输入框
window.onload = function() {
  document.getElementById('pwd').focus();
};
</script>
</body>
</html>
