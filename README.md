# ClaimMonthlyService1
@{
    ViewData["Title"] = "Contract Monthly Claim System";
}

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <title>@ViewData["Title"]</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        body {
            background: linear-gradient(135deg,#0072ff,#00c6ff);
            font-family: 'Segoe UI',sans-serif;
        }

        .card {
            margin-top: 50px;
            padding: 30px;
            border-radius: 15px;
            background-color: #fff;
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
        }

        .hidden {
            display: none;
        }

        .status-approved {
            color: #28a745;
            font-weight: bold;
        }

        .status-rejected {
            color: #dc3545;
            font-weight: bold;
        }

        .status-pending {
            color: #ffb400;
            font-weight: bold;
        }

        .progress-container {
            width: 100%;
            background: #e8f0fe;
            border-radius: 10px;
            overflow: hidden;
            height: 8px;
        }

        .progress-bar {
            height: 8px;
            background: linear-gradient(90deg,#0072ff,#00c6ff);
            width: 0%;
            transition: width 0.5s ease-in-out;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="card">
            <h2 id="formTitle">Login</h2>

            <!-- Login Form -->
            <form id="loginForm" onsubmit="return loginUser();">
                <div class="mb-2"><label>Email</label><input type="email" id="loginEmail" class="form-control" required /></div>
                <div class="mb-2">
                    <label>Password</label><input type="password" id="loginPassword" class="form-control" required />
                    <span style="cursor:pointer;color:#0072ff;" onclick="togglePassword('loginPassword')">Show Password</span>
                </div>
                <button type="submit" class="btn btn-primary w-100">Login</button>
            </form>

            <!-- Register Form -->
            <form id="registerForm" class="hidden" onsubmit="return registerUser();">
                <div class="mb-2"><label>Full Name</label><input type="text" id="registerName" class="form-control" required /></div>
                <div class="mb-2"><label>Email</label><input type="email" id="registerEmail" class="form-control" required /></div>
                <div class="mb-2"><label>Password</label><input type="password" id="registerPassword" class="form-control" required /></div>
                <div class="mb-2">
                    <label>Role</label>
                    <select id="registerRole" class="form-select" required>
                        <option value="">-- Select Role --</option>
                        <option>Lecturer</option>
                        <option>Programme Coordinator</option>
                        <option>Academic Manager</option>
                        <option>HR</option>
                    </select>
                </div>
                <button type="submit" class="btn btn-primary w-100">Register</button>
            </form>

            <button id="switchBtn" class="btn btn-link mt-2" onclick="switchForm()">Register</button>

            <!-- Dashboard -->
            <div id="dashboard" class="hidden mt-4">
                <h3>Welcome, <span id="userName"></span> (<span id="userRole"></span>)</h3>
                <p>Email: <span id="userEmail"></span></p>

                <!-- Lecturer Section -->
                <div id="lecturerSection" class="hidden mt-3">
                    <h4>Submit New Claim</h4>
                    <form id="claimForm" onsubmit="return submitClaim();">
                        <div class="mb-2"><label>Title</label><input type="text" id="claimTitle" class="form-control" required /></div>
                        <div class="mb-2"><label>Description</label><textarea id="claimDescription" class="form-control" rows="2" required></textarea></div>
                        <div class="mb-2"><label>Hours Worked</label><input type="number" id="hoursWorked" class="form-control" min="0" step="0.1" required /></div>
                        <div class="mb-2"><label>Hourly Rate (R)</label><input type="number" id="hourRate" class="form-control" min="0" step="0.01" required /></div>
                        <div class="mb-2"><label>Total Amount: <span id="totalAmount">R0.00</span></label></div>
                        <button type="submit" class="btn btn-info">Submit Claim</button>
                    </form>
                </div>

                <!-- HR Section -->
                <div id="hrSection" class="hidden mt-3">
                    <h4>Lecturer Management</h4>
                    <table class="table table-bordered table-striped">
                        <thead>
                            <tr><th>Name</th><th>Email</th><th>Role</th><th>Action</th></tr>
                        </thead>
                        <tbody id="lecturerTable"></tbody>
                    </table>
                    <button class="btn btn-secondary" onclick="exportCSV()">Export All Claims CSV</button>
                </div>

                <!-- Coordinator/Manager Filter -->
                <div id="filters" class="mt-3 hidden">
                    <label>Status Filter:</label>
                    <select id="statusFilter" class="form-select w-auto" onchange="renderClaims()">
                        <option value="">All</option>
                        <option>Pending</option>
                        <option>Approved</option>
                        <option>Rejected</option>
                    </select>
                </div>

                <!-- Claims Table -->
                <div class="mt-4">
                    <h4>Claims</h4>
                    <table class="table table-bordered table-striped" id="claimsTable">
                        <thead>
                            <tr>
                                <th>User</th>
                                <th>Title</th>
                                <th>Description</th>
                                <th>Hours</th>
                                <th>Rate</th>
                                <th>Amount</th>
                                <th>Status</th>
                                <th>Progress</th>
                                <th>Action</th>
                            </tr>
                        </thead>
                        <tbody></tbody>
                    </table>
                </div>

                <button class="btn btn-danger mt-3" onclick="logoutUser()">Logout</button>
            </div>
        </div>
    </div>

    <script>
        let currentForm="login";
        let currentUser=JSON.parse(localStorage.getItem("currentUser")||"null");
        const Users=JSON.parse(localStorage.getItem("users")||"[]");
        if(currentUser){ showDashboard(); }

        function switchForm(){
            document.getElementById("loginForm").classList.toggle("hidden");
            document.getElementById("registerForm").classList.toggle("hidden");
            document.getElementById("formTitle").innerText=currentForm==="login"?"Register":"Login";
            document.getElementById("switchBtn").innerText=currentForm==="login"?"Back to Login":"Register";
            currentForm=currentForm==="login"?"register":"login";
        }

        function togglePassword(id){ const input=document.getElementById(id); input.type=input.type==="password"?"text":"password"; }

        function loginUser(){
            const email=document.getElementById("loginEmail").value;
            const password=document.getElementById("loginPassword").value;
            const user=Users.find(u=>u.Email===email&&u.Password===password);
            if(!user){ alert("Invalid credentials"); return false; }
            currentUser=user; localStorage.setItem("currentUser",JSON.stringify(user)); showDashboard(); return false;
        }

        function registerUser(){
            const name=document.getElementById("registerName").value;
            const email=document.getElementById("registerEmail").value;
            const password=document.getElementById("registerPassword").value;
            const role=document.getElementById("registerRole").value;
            if(Users.some(u=>u.Email===email)){ alert("Email already registered"); return false; }
            const user={FullName:name,Email:email,Password:password,Role:role,Claims:[]};
            Users.push(user); localStorage.setItem("users",JSON.stringify(Users));
            currentUser=user; localStorage.setItem("currentUser",JSON.stringify(currentUser));
            showDashboard(); return false;
        }

        function showDashboard(){
            document.getElementById("loginForm").classList.add("hidden");
            document.getElementById("registerForm").classList.add("hidden");
            document.getElementById("switchBtn").classList.add("hidden");
            document.getElementById("dashboard").classList.remove("hidden");
            document.getElementById("userName").innerText=currentUser.FullName;
            document.getElementById("userEmail").innerText=currentUser.Email;
            document.getElementById("userRole").innerText=currentUser.Role;
            document.getElementById("lecturerSection").classList.toggle("hidden",currentUser.Role!=="Lecturer");
            document.getElementById("filters").classList.toggle("hidden",!["Programme Coordinator","Academic Manager","HR"].includes(currentUser.Role));
            document.getElementById("hrSection").classList.toggle("hidden",currentUser.Role!=="HR");
            renderClaims();
            if(currentUser.Role==="HR"){ renderLecturers(); }
        }

        // Lecturer auto-calc total
        document.getElementById("hoursWorked")?.addEventListener("input",calcTotal);
        document.getElementById("hourRate")?.addEventListener("input",calcTotal);
        function calcTotal(){
            const hours=parseFloat(document.getElementById("hoursWorked").value)||0;
            const rate=parseFloat(document.getElementById("hourRate").value)||0;
            document.getElementById("totalAmount").innerText="R"+(hours*rate).toFixed(2);
        }

        // Submit claim
        function submitClaim(){
            const title=document.getElementById("claimTitle").value;
            const desc=document.getElementById("claimDescription").value;
            const hours=parseFloat(document.getElementById("hoursWorked").value);
            const rate=parseFloat(document.getElementById("hourRate").value);
            if(hours<=0||rate<=0){ alert("Hours and rate must be positive"); return false; }

            let status="Pending";
            if(hours>50 || rate>500) status="Rejected";

            const claim={ClaimTitle:title,Description:desc,Hours:hours,Rate:rate,Amount:(hours*rate).toFixed(2),Status:status,Progress:0,UserName:currentUser.FullName};
            currentUser.Claims.push(claim); updateUserData();
            document.getElementById("claimForm").reset();
            document.getElementById("totalAmount").innerText="R0.00";

            const timer=setInterval(()=>{
                if(claim.Progress<100){ claim.Progress+=10; updateUserData(); renderClaims(); } else clearInterval(timer);
            },1000);

            if(status!=="Rejected"){ setTimeout(()=>{ claim.Status="Approved"; claim.Progress=100; updateUserData(); renderClaims(); },10000); }
            renderClaims(); return false;
        }

        function updateUserData(){
            const index=Users.findIndex(u=>u.Email===currentUser.Email);
            if(index>=0){ Users[index]=currentUser; localStorage.setItem("users",JSON.stringify(Users)); localStorage.setItem("currentUser",JSON.stringify(currentUser)); }
        }

        function renderClaims(){
            const tbody=document.querySelector("#claimsTable tbody"); tbody.innerHTML="";
            let allClaims=[];
            if(["Programme Coordinator","Academic Manager","HR"].includes(currentUser.Role)){
                Users.forEach(u=>u.Claims.forEach(c=>allClaims.push({...c,UserName:u.FullName})));
            } else allClaims=currentUser.Claims;

            const filter=document.getElementById("statusFilter")?.value;
            if(filter) allClaims=allClaims.filter(c=>c.Status===filter);

            allClaims.forEach(c=>{
                const row=tbody.insertRow();
                row.insertCell(0).innerText=c.UserName;
                row.insertCell(1).innerText=c.ClaimTitle;
                row.insertCell(2).innerText=c.Description;
                row.insertCell(3).innerText=c.Hours;
                row.insertCell(4).innerText="R"+c.Rate;
                row.insertCell(5).innerText="R"+c.Amount;
                const statusCell=row.insertCell(6); statusCell.innerText=c.Status; statusCell.className="status-"+c.Status.toLowerCase();
                const progressCell=row.insertCell(7); const prog=document.createElement("div"); prog.className="progress-container"; const bar=document.createElement("div"); bar.className="progress-bar"; bar.style.width=c.Progress+"%"; prog.appendChild(bar); progressCell.appendChild(prog);
                const actionCell=row.insertCell(8);
                if(["Programme Coordinator","Academic Manager"].includes(currentUser.Role)){
                    const approveBtn=document.createElement("button"); approveBtn.className="btn btn-success btn-sm me-1"; approveBtn.innerText="Approve"; approveBtn.onclick=()=>{c.Status="Approved"; c.Progress=100; updateUserData(); renderClaims();}
                    const rejectBtn=document.createElement("button"); rejectBtn.className="btn btn-danger btn-sm"; rejectBtn.innerText="Reject"; rejectBtn.onclick=()=>{c.Status="Rejected"; c.Progress=100; updateUserData(); renderClaims();}
                    actionCell.appendChild(approveBtn); actionCell.appendChild(rejectBtn);
                } else actionCell.innerText="-";
            });
        }

        // HR: Render lecturer table
        function renderLecturers(){
            const tbody=document.getElementById("lecturerTable");
            tbody.innerHTML="";
            Users.filter(u=>u.Role==="Lecturer").forEach((lect,index)=>{
                const row=tbody.insertRow();
                row.insertCell(0).innerText=lect.FullName;
                row.insertCell(1).innerText=lect.Email;
                row.insertCell(2).innerText=lect.Role;
                const actionCell=row.insertCell(3);
                const editBtn=document.createElement("button"); editBtn.className="btn btn-warning btn-sm"; editBtn.innerText="Edit"; editBtn.onclick=()=>editLecturer(index);
                actionCell.appendChild(editBtn);
            });
        }

        // HR Edit
        function editLecturer(index){
            const lect=Users.filter(u=>u.Role==="Lecturer")[index];
            const newName=prompt("Update name:",lect.FullName);
            const newEmail=prompt("Update email:",lect.Email);
            if(newName) lect.FullName=newName;
            if(newEmail) lect.Email=newEmail;
            Users[Users.findIndex(u=>u.Email===lect.Email)]=lect;
            localStorage.setItem("users",JSON.stringify(Users));
            renderLecturers();
        }

        // Export CSV
        function exportCSV(){
            let allClaims=[];
            Users.forEach(u=>u.Claims.forEach(c=>allClaims.push({...c,UserName:u.FullName,Email:u.Email})));
            const csvRows=[["User","Email","Title","Description","Hours","Rate","Amount","Status"]];
            allClaims.forEach(c=>csvRows.push([c.UserName,c.Email,c.ClaimTitle,c.Description,c.Hours,c.Rate,c.Amount,c.Status]));
            const csvContent="data:text/csv;charset=utf-8,"+csvRows.map(e=>e.join(",")).join("\n");
            const link=document.createElement("a"); link.setAttribute("href",csvContent); link.setAttribute("download","claims_report.csv"); link.click();
        }

        // Logout
        function logoutUser(){
            currentUser=null;
            localStorage.removeItem("currentUser");
            document.getElementById("dashboard").classList.add("hidden");
            document.getElementById("loginForm").classList.remove("hidden");
            document.getElementById("switchBtn").classList.remove("hidden");
            document.getElementById("loginEmail").value="";
            document.getElementById("loginPassword").value="";
        }
    </script>
</body>
</html>
