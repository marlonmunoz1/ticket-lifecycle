<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Ticket Lifecycle: Intake Through Resolution</h1>
This tutorial outlines the lifecycle of a ticket from intake to resolution within the open-source help desk ticketing system osTicket.<br />



<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 11</b> (25H2)

<h2>Ticket Lifecycle Stages</h2>

- Intake
- Assignment and Communication
- Working the Issue
- Resolution

<h2>Lifecycle Stages</h2>

<h3>To begin this lab connect to Windows Virtual Machine from Azure</h3><br>

<h3>Ticket 1 - Intake</h3><br>

<p>A - Go to <a href="http://localhost/osTicket">client osTicket portal</a>and create a new ticket. </p><br>
<img width="849" height="752" alt="Screenshot from 2026-12-28 15-05-52" src="https://github.com/user-attachments/assets/8a9281df-f28f-4982-b10e-c2194ee20754" /><br><br>



<h3>Ticket 1 - Assignment and Communication</h3><br>

<p>A - Now login to osTicket(login as John from Support Department).</p><br>

<p>B - You will notice John cannot change any settings on the ticket and can only view it. For this we will need to sign out and sign back in as admin to change John's access from "View only" to "All Access".</p><br>
<img width="909" height="572" alt="change access john to all" src="https://github.com/user-attachments/assets/00474493-d573-40d7-9bd5-ea7c26e9ee14" /><br><br>

<p>C - Now that John has all access, we can now change ticket settings. We will update Priority Level to emergency in this ticket because the whole online banking system is down which is very troublesome for everyone involved.</p><br>
<img width="650" height="256" alt="update priority level" src="https://github.com/user-attachments/assets/1bf8d9bd-ec0f-4f71-8fed-9939c504a781" /><br><br>

<p>D - We will update SLA Plan to Sev-A due to the high urgency on this ticket.</p><br>
<img width="647" height="248" alt="Sev-A" src="https://github.com/user-attachments/assets/f295c3bb-e1e3-4c77-a6b0-47925a50d0a8" /><br><br>

<p>E - We will lastly change the help topic from General Inquiry to Business Critical Outage to accurately log this incident.</p><br>
<img width="645" height="320" alt="help topic change" src="https://github.com/user-attachments/assets/299e3383-2062-4892-817f-03e1245d5d53" /><br><br>

<h3>Ticket 1 - Working the Issue</h3><br>

<p>A - Now that we updated the Ticket's information accurately, we will post an update to the ticket.</p><br>
<img width="918" height="196" alt="post reply" src="https://github.com/user-attachments/assets/25aa98fd-c43b-4b4b-86a0-e8d36549cb5d" /><br><br>

<p>B - We will escalate this ticket to the SysAdmins Department(Jane Doe) due to high severity.</p><br>
<img width="918" height="196" alt="post reply" src="https://github.com/user-attachments/assets/a6babdf2-e547-4b74-9509-68eb58f7cd10" /><br><br>

<p>C - Log out of John Doe account and now log in to Jane Doe Agent Account.</p><br>

<p>D - Post an update on the ticket from the Jane Doe Account from SysAdmins Department.</p><br>
<img width="906" height="474" alt="reply jane doe" src="https://github.com/user-attachments/assets/255e3452-bbdb-4734-84a3-334b9fcff74f" /><br><br>

<h3>Ticket 1 - Resolution</h3><br>

<p>A - Post Solution to ticket and you may now set ticket as resolved.</p><br>
<img width="904" height="318" alt="post solution and close ticket" src="https://github.com/user-attachments/assets/76125558-a8b3-490a-a88e-3890a694f4c9" /><br><br>



<h3>Ticket 2 - Intake</h3><br>

<p>A - Create another ticket from <a href="http://localhost/osTicket">client osTicket portal</a><a> osTicket client portal.</a></p><br>
<img width="832" height="780" alt="create ticket 3" src="https://github.com/user-attachments/assets/affbc679-fe3d-4fec-9156-c23bf724151c" /><br>

<h3>Ticket 2 - Assignment and Communication</h3><br>

<p>A - Log out of Jane Doe Agent Account and log back into John's Account. Set Priority High and SLA Plan to Sev-A since CFO's laptop is needed for an important meeting.</p><br>
<img width="895" height="241" alt="high priority 2" src="https://github.com/user-attachments/assets/dfb95fc1-a4b3-422e-95ae-b7cce1656852" /><br><br>

<p>B - Also keep Department assigned to support since this is a technical issue that Support department can take a look at.</p>



<h3>Ticket 2 - Working the Issue</h3><br>

<p>A - Post any details and findings of ticket issue and log it in ticket.</p><br>
<img width="902" height="665" alt="Reponse 1" src="https://github.com/user-attachments/assets/b3195213-c502-4fab-9e83-4ce9b14ef41a" /><br><br>

<h3>Ticket 2 - Resolution</h3><br>
<p>A - Once solution has been found, post the findings to the ticket to log. Set ticket to resolved.</p><br>
<img width="909" height="220" alt="solution " src="https://github.com/user-attachments/assets/b24f84fe-2925-43c2-8de2-24ea88e09b3c" /><br><br>


<h3>This osTicket -ticket lifecycle lab is concluded.</h3>
<br />
