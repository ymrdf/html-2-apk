<!DOCTYPE html>
<html>
<head>
<title>Medical Collection App - Navana</title>
<style>
body{font-family:Arial;max-width:900px;margin:auto;padding:10px;}
input,button,select{width:100%;padding:8px;margin:5px 0;box-sizing:border-box;}
button{cursor:pointer;border:none;border-radius:5px;color:white;}
.hidden{display:none;}
h2,h3{margin-top:10px;}
a{cursor:pointer;color:blue;text-decoration:underline;}
.top-boxes{display:flex;justify-content:space-between;margin-bottom:10px;}
.box{width:48%;text-align:center;padding:10px;border-radius:5px;color:white;}
#marketDueBox{background:red;}
#collectionBox{background:green;}
#appFooter{position:fixed;bottom:10px;width:90%;display:flex;justify-content:space-between;}
#appFooter button{width:48%;padding:5px;font-size:12px;}
table{width:100%;border-collapse:collapse;margin-top:10px;}
table, th, td{border:1px solid #000;}
th,td{padding:5px;text-align:center;}
</style>
</head>
<body>

<!-- ===== Login Screen ===== -->
<div id="loginDiv">
<h2>Login</h2>
<input id="loginEmail" placeholder="Email">
<input id="loginPassword" type="password" placeholder="Password">
<button style="background:#007bff;" onclick="login()">Login</button>
<p><a onclick="showForgetPassword()">Forgot Password?</a></p>
<p><a onclick="showSignup()">Create New Account</a></p>
</div>

<!-- ===== Forget Password ===== -->
<div id="forgetDiv" class="hidden">
<h2>Reset Password</h2>
<input id="fpEmail" placeholder="Enter your Email">
<input id="fpNewPass" type="password" placeholder="New Password">
<button style="background:#dc3545;" onclick="resetPassword()">Set New Password</button>
<p><a onclick="showLogin()">Back to Login</a></p>
</div>

<!-- ===== Signup Screen ===== -->
<div id="signupDiv" class="hidden">
<h2>Create Account</h2>
<input id="signupEmail" placeholder="Email">
<input id="signupUsername" placeholder="Username">
<input id="signupPassword" type="password" placeholder="Password">
<select id="signupRole">
  <option value="MPI">MPI (Navana)</option>
  <option value="DA">DA (Navana)</option>
  <option value="MI">MI (Navana)</option>
</select>
<button style="background:#28a745;" onclick="signup()">Signup</button>
<p><a onclick="showLogin()">Back to Login</a></p>
</div>

<!-- ===== App Dashboard ===== -->
<div id="appDiv" class="hidden">
<h2 id="dashboardTitle">Dashboard</h2>
<div class="top-boxes">
<div class="box" id="marketDueBox">Market Due: <span id="marketDue">0</span></div>
<div class="box" id="collectionBox">Today Collection: <span id="todayCollection">0</span></div>
</div>
<div class="top-boxes">
<div class="box" style="background:#007bff;">Total Collection: <span id="totalCollection">0</span></div>
<div class="box" style="background:#28a745;">Daily DA Collection: <span id="dailyDACollection">0</span></div>
</div>

<h3>User: <span id="userName"></span> (Role: <span id="userRole"></span>)</h3>

<div id="passwordChangeDiv" class="hidden">
<h3>Change Password</h3>
<input id="oldPass" placeholder="Old Password">
<input id="newPass" placeholder="New Password">
<button style="background:#17a2b8;" onclick="changePassword()">Submit</button>
<button style="background:#6c757d;" onclick="cancelPasswordChange()">Cancel</button>
</div>

<hr>
<div id="mpiActions">
<h3>Add Customer (MPI Only)</h3>
<input id="customerName" placeholder="Customer Name">
<button style="background:#28a745;" onclick="addCustomer()">Add Customer</button>
</div>

<h3>Customers</h3>
<ul id="customerList"></ul>

<div id="customerDetails" class="hidden">
<h3 id="customerTitle"></h3>
<div>
<div>Balance: <span id="custBalance">0</span></div>
<div>Total Collection: <span id="custTotal">0</span></div>
<div>Today Collection: <span id="custToday">0</span></div>
</div>

<input id="balanceAmount" type="number" placeholder="Add Balance">
<button style="background:#ffc107;" onclick="addCustomerBalance()">Add Balance</button>

<input id="collectionAmount" type="number" placeholder="Add Collection">
<button style="background:#28a745;" onclick="addCollection()">Add Collection</button>

<h4>Collection History</h4>
<ul id="collectionList"></ul>
<button style="background:#6c757d;" onclick="closeCustomerDetails()">Close</button>
</div>

<hr>
<h3>Pending DA Approvals (MPI Only)</h3>
<ul id="pendingList"></ul>

</div>

<!-- ===== Footer Buttons ===== -->
<div id="appFooter" class="hidden">
<button style="background:#17a2b8;" onclick="showChangePassword()">Change Password</button>
<button style="background:#dc3545;" onclick="logout()">Logout</button>
</div>

<script>
// ===== Initialize =====
if(!localStorage.getItem("users")) localStorage.setItem("users", JSON.stringify([]));
if(!localStorage.getItem("customers")) localStorage.setItem("customers", JSON.stringify([]));
if(!localStorage.getItem("collections")) localStorage.setItem("collections", JSON.stringify([]));

let currentUser=null;
let currentCustomerId=null;

function loadData(){
  return {
    users: JSON.parse(localStorage.getItem("users")),
    customers: JSON.parse(localStorage.getItem("customers")),
    collections: JSON.parse(localStorage.getItem("collections"))
  };
}
function saveData(data){
  localStorage.setItem("users", JSON.stringify(data.users));
  localStorage.setItem("customers", JSON.stringify(data.customers));
  localStorage.setItem("collections", JSON.stringify(data.collections));
}

// ===== Navigation =====
function showLogin(){document.getElementById("loginDiv").classList.remove("hidden");document.getElementById("signupDiv").classList.add("hidden");document.getElementById("forgetDiv").classList.add("hidden");document.getElementById("appDiv").classList.add("hidden");document.getElementById("appFooter").classList.add("hidden");}
function showSignup(){document.getElementById("signupDiv").classList.remove("hidden");document.getElementById("loginDiv").classList.add("hidden");document.getElementById("forgetDiv").classList.add("hidden");}
function showForgetPassword(){document.getElementById("forgetDiv").classList.remove("hidden");document.getElementById("loginDiv").classList.add("hidden");document.getElementById("signupDiv").classList.add("hidden");}

// ===== Signup =====
function signup(){
  const email=document.getElementById("signupEmail").value.trim();
  const uname=document.getElementById("signupUsername").value.trim();
  const pass=document.getElementById("signupPassword").value.trim();
  const role=document.getElementById("signupRole").value;
  if(!email||!uname||!pass||!role){alert("Enter all fields"); return;}
  const data=loadData();
  if(data.users.find(u=>u.username===uname||u.email===email)){alert("User exists");return;}
  const approved=(role==="MPI"||role==="MI")?true:false;
  data.users.push({email,username:uname,password:pass,role,approved});
  saveData(data);
  alert("Signup success. "+(approved?"You can login":"Waiting MPI approval"));
  showLogin();
}

// ===== Login =====
function login(){
  const email=document.getElementById("loginEmail").value.trim();
  const pass=document.getElementById("loginPassword").value.trim();
  const data=loadData();
  const u=data.users.find(x=>x.email===email && x.password===pass);
  if(!u){alert("Invalid login");return;}
  if(u.role==="DA" && !u.approved){alert("Waiting MPI approval");return;}
  currentUser=u;
  document.getElementById("loginDiv").classList.add("hidden");
  document.getElementById("appDiv").classList.remove("hidden");
  document.getElementById("appFooter").classList.remove("hidden");
  document.getElementById("userName").innerText=currentUser.username;
  document.getElementById("userRole").innerText=currentUser.role;
  document.getElementById("dashboardTitle").innerText=currentUser.role+" Dashboard";
  if(currentUser.role!=="MPI") document.getElementById("mpiActions").style.display="none";
  renderPendingDA();
  renderCustomers();
  calculateDashboard();
}

// ===== Forget Password =====
function resetPassword(){
  const email=document.getElementById("fpEmail").value.trim();
  const newP=document.getElementById("fpNewPass").value.trim();
  if(!email||!newP){alert("Enter all fields");return;}
  const data=loadData();
  const u=data.users.find(x=>x.email===email);
  if(!u){alert("Email not found");return;}
  u.password=newP;
  saveData(data);
  alert("Password reset success");
  showLogin();
}

// ===== Password Change =====
function showChangePassword(){document.getElementById("passwordChangeDiv").classList.remove("hidden");}
function cancelPasswordChange(){document.getElementById("passwordChangeDiv").classList.add("hidden");}
function changePassword(){
  const oldP=document.getElementById("oldPass").value.trim();
  const newP=document.getElementById("newPass").value.trim();
  if(!oldP||!newP){alert("Enter all fields");return;}
  if(oldP!==currentUser.password){alert("Old password wrong");return;}
  const data=loadData();
  const u=data.users.find(x=>x.username===currentUser.username);
  u.password=newP;
  saveData(data);
  currentUser.password=newP;
  alert("Password changed");
  cancelPasswordChange();
}

// ===== Logout =====
function logout(){currentUser=null; location.reload();}

// ===== Pending DA Approval =====
function renderPendingDA(){
  if(currentUser.role!=="MPI") return;
  const data=loadData();
  const list=document.getElementById("pendingList");
  list.innerHTML="";
  data.users.filter(u=>u.role==="DA" && !u.approved).forEach(u=>{
    const li=document.createElement("li");
    li.innerHTML=`${u.username} <button style="background:#28a745;" onclick="approveDA('${u.username}')">Approve</button>`;
    list.appendChild(li);
  });
}
function approveDA(uname){
  const data=loadData();
  const u=data.users.find(x=>x.username===uname);
  u.approved=true;
  saveData(data);
  alert(uname+" approved");
  renderPendingDA();
}

// ===== Customers / Collection / Balance =====
function addCustomer(){if(currentUser.role!=="MPI"){alert("Only MPI can add");return;}const name=document.getElementById("customerName").value.trim();if(!name)return;const data=loadData();data.customers.push({id:Date.now(),name,balance:0});saveData(data);document.getElementById("customerName").value="";renderCustomers();}
function renderCustomers(){const data=loadData();const list=document.getElementById("customerList");list.innerHTML="";data.customers.forEach(c=>{const li=document.createElement("li");li.innerHTML=`<span>${c.name}</span><span><button style="background:#17a2b8;" onclick="openCustomer(${c.id})">Details</button>${currentUser.role==="MPI"?`<button style="background:#dc3545;" onclick="deleteCustomer(${c.id})">Delete</button>`:""}</span>`;list.appendChild(li);});}
function deleteCustomer(id){if(currentUser.role!=="MPI") return;if(!confirm("Delete customer?")) return;const data=loadData();data.customers=data.customers.filter(c=>c.id!==id);data.collections=data.collections.filter(c=>c.customerId!==id);saveData(data);renderCustomers();calculateDashboard();}
function openCustomer(id){currentCustomerId=id;document.getElementById("customerDetails").classList.remove("hidden");renderCustomerDetails();}
function closeCustomerDetails(){currentCustomerId=null;document.getElementById("customerDetails").classList.add("hidden");}
function addCustomerBalance(){if(currentUser.role!=="MPI") return;const amt=Number(document.getElementById("balanceAmount").value);if(!amt||amt<=0)return alert("Enter valid amount");const data=loadData();const cust=data.customers.find(c=>c.id===currentCustomerId);cust.balance+=amt;saveData(data);document.getElementById("balanceAmount").value="";renderCustomerDetails();calculateDashboard();}
function addCollection(){const amt=Number(document.getElementById("collectionAmount").value);if(!amt||amt<=0)return alert("Enter valid amount");const data=loadData();const cust=data.customers.find(c=>c.id===currentCustomerId);if(cust.balance<amt)return alert("Not enough balance");cust.balance-=amt;data.collections.push({customerId:currentCustomerId,amount:amt,date:new Date().toLocaleDateString(),by:currentUser.username,role:currentUser.role});saveData(data);document.getElementById("collectionAmount").value="";renderCustomerDetails();calculateDashboard();}
function renderCustomerDetails(){const data=loadData();const cust=data.customers.find(c=>c.id===currentCustomerId);const list=document.getElementById("collectionList");list.innerHTML="";let total=0,today=0;const todayDate=new Date().toLocaleDateString();data.collections.filter(c=>c.customerId===currentCustomerId).forEach(c=>{total+=c.amount;if(c.date===todayDate) today+=c.amount;const li=document.createElement("li");li.innerText=`${c.date} | ${c.role} | ${c.by} | ${c.amount}`;list.appendChild(li);});document.getElementById("custBalance").innerText=cust.balance;document.getElementById("custTotal").innerText=total;document.getElementById("custToday").innerText=today;}

// ===== Dashboard =====
function calculateDashboard(){const data=loadData();let market=0,today=0,total=0,dailyDA=0;const todayDate=new Date().toLocaleDateString();data.customers.forEach(c=>{market+=c.balance;data.collections.filter(col=>col.customerId===c.id).forEach(col=>{total+=col.amount;if(col.date===todayDate) today+=col.amount;if(col.role==="DA" && col.date===todayDate) dailyDA+=col.amount;});});document.getElementById("marketDue").innerText=market;document.getElementById("todayCollection").innerText=today;document.getElementById("totalCollection").innerText=total;document.getElementById("dailyDACollection").innerText=dailyDA;}
</script>
</body>
</html>
