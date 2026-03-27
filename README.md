<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Royal Oak Investments</title>

<style>
body {
  margin: 0;
  font-family: Arial;
  background: #eef3f8;
}

/* Header */
.header {
  background: linear-gradient(to right, #0d6efd, #0a58ca);
  color: white;
  text-align: center;
  padding: 30px 20px;
  border-bottom-left-radius: 30px;
  border-bottom-right-radius: 30px;
}

.header h1 {
  margin: 0;
}

.card {
  background: linear-gradient(to right, #0d6efd, #0a58ca);
  color: white;
  margin: -30px 20px 20px;
  padding: 20px;
  border-radius: 20px;
}

.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
  padding: 0 20px 20px;
}

.box {
  background: white;
  padding: 20px;
  text-align: center;
  border-radius: 15px;
  box-shadow: 0 5px 10px rgba(0,0,0,0.1);
}

.nav {
  position: fixed;
  bottom: 0;
  width: 100%;
  background: white;
  display: flex;
  justify-content: space-around;
  padding: 10px 0;
  border-top: 1px solid #ccc;
}

.nav div {
  text-align: center;
  font-size: 12px;
}
</style>
</head>

<body>

<div class="header">
  <h1>Royal Oak</h1>
  <p>Your Financial Growth Partner</p>
</div>

<div class="card">
  <h2>KSH 0.00</h2>
  <p>Current Balance</p>
</div>

<div class="grid">
  <div class="box">Deposit</div>
  <div class="box">Withdraw</div>
  <div class="box">Daily Income</div>
  <div class="box">Investments</div>
</div>

<div class="nav">
  <div>Home</div>
  <div>Packages</div>
  <div>Link</div>
  <div>Profile</div>
</div>

</body>
</html>
