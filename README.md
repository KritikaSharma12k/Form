<!DOCTYPE html>
<html>
<head>
  <title>Create Account</title>
  <style>
    body { font-family: Tahoma; }
    .field { margin-bottom: 10px; }
    .error { color: crimson; font-size: 12px; }
    .success { color: green; }
    button { background: navy; color: white; border: none; padding: 8px 15px; }
  </style>
</head>
<body>

<h2>Create Account</h2>
<form id="signup">
  <div class="field">
    <input id="fn" type="text" placeholder="First Name">
    <span class="error" id="errFn"></span>
  </div>
  <div class="field">
    <input id="ln" type="text" placeholder="Last Name">
    <span class="error" id="errLn"></span>
  </div>
  <div class="field">
    <input id="em" type="text" placeholder="Email">
    <span class="error" id="errEm"></span>
  </div>
  <div class="field">
    <input id="phn" type="text" placeholder="Phone">
    <span class="error" id="errPh"></span>
  </div>
  <div class="field">
    <input id="ws" type="text" placeholder="Website">
    <span class="error" id="errWs"></span>
  </div>
  <div class="field">
    <input id="p1" type="password" placeholder="Password">
  </div>
  <div class="field">
    <input id="p2" type="password" placeholder="Confirm">
    <span class="error" id="errPw"></span>
  </div>
  <button type="submit">Register</button>
</form>

<p id="finalMsg"></p>

<script>
document.getElementById("signup").addEventListener("submit", function(e){
  e.preventDefault();
  let fn=document.getElementById("fn").value.trim();
  let ln=document.getElementById("ln").value.trim();
  let em=document.getElementById("em").value.trim();
  let ph=document.getElementById("phn").value.trim();
  let ws=document.getElementById("ws").value.trim();
  let p1=document.getElementById("p1").value;
  let p2=document.getElementById("p2").value;
  let ok=true;

  document.querySelectorAll(".error").forEach(x=>x.textContent="");

  if(fn==""){document.getElementById("errFn").textContent="Required"; ok=false;}
  if(ln==""){document.getElementById("errLn").textContent="Required"; ok=false;}
  if(!/^[^ ]+@[^ ]+\.[^ ]+$/.test(em)){document.getElementById("errEm").textContent="Invalid"; ok=false;}
  if(!/^\d{10}$/.test(ph)){document.getElementById("errPh").textContent="10 digits only"; ok=false;}
  if(ws==""){document.getElementById("errWs").textContent="Required"; ok=false;}
  if(p1!==p2){document.getElementById("errPw").textContent="Not matching"; ok=false;}

  if(ok){
    document.getElementById("finalMsg").textContent="Success!";
    document.getElementById("finalMsg").className="success";
    this.reset();
  }
});
</script>
</body>
</html>
