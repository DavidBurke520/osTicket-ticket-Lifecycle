<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Ticket Lifecycle: Intake Through Resolution</h1>
Welcome back. The last tutorial was to set up the osTicket system with all the databases and users needed, and to role-play some scenarios for an average day as a help desk employee. This tutorial outlines the lifecycle of a ticket from intake to resolution within the open-source help desk ticketing system osTicket.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>Ticket Lifecycle Stages</h2>

- Intake: Users can submit tickets with issues
- Assignment and Communication: Tickets are assigned, and Communication starts
- Working the Issue: Agents find solutions and update tickets.
- Resolution: Tickets are resolved and closed.

<h2>Lifecycle Stages</h2>

<p>
<img width="1914" height="1078" alt="1" src="https://github.com/user-attachments/assets/86d0ef24-6667-4817-887f-21b2f3b1b038" />
<img width="1917" height="1079" alt="2" src="https://github.com/user-attachments/assets/12e86a1e-41a0-4ef0-9b9b-dbeaacaa6309" />
</p>
<p>
First, we will need to log in as an end user. Log in as Karen, and create a ticket. Karen started her day with a smile, but quickly noticed that the entire online banking system was down. Let's make a ticket to get it fixed.
Log in as an end user, Karen, at (localhost/osTicket/). Click  “Open a ticket”. Select the help topic of Report a Problem. The Issue Summary would be: “The entire online banking system is down.” In the comment Field, simply put: “Users don’t have access to the online banking system; they can't log in.”
</p>
<br />

<p>
<img width="1919" height="1079" alt="3" src="https://github.com/user-attachments/assets/f17e88ad-7354-4057-9dac-c67d61354caf" />
<img width="1919" height="1079" alt="4" src="https://github.com/user-attachments/assets/6ff8a060-4df6-4a18-845e-4c6633b0cb34" />
</p>
<p>
Now we need to switch roles and log in as John, a company help desk employee. Log in as John by opening a web browser and entering localhost/osTicket/scp/login.php. You should see the ticket we created for Karen. Open up the ticket so we can evaluate what is going on and find a solution to help Karen. Notice the priority, Assigned to, and the SLA. Change the help topic to Business Critical Outage. This is a significant issue beyond your pay grade. You need to assign it to someone higher up, like Jane. She is part of the Online Banking team and an expert at solving these issues.
</p>
<br />

<p>
<img width="1919" height="1079" alt="4" src="https://github.com/user-attachments/assets/6ff8a060-4df6-4a18-845e-4c6633b0cb34" /></p>
<p>
Log in as Jane now and complete the ticket. Jane has figured out the issue is with the new update. She solves the problem by rolling back the software to the previous version. Set the ticket to resolved after the issue has been fixed.
</p>
<br />

<p>
<img width="1919" height="1079" alt="6" src="https://github.com/user-attachments/assets/0ea5db56-d3e2-4239-b904-672f992cb355" />
</p>
<p>
Let's run one more scenario. Today, John starts his day with a ticket that states the accounting department can't use the Adobe software. He determines he can fix the issue and assigns it to himself with an SLA of Sev-C. After fixing the problem, John sets the status as resolved.
</p>
<br />
