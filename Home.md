# Welcome to the Azure Virtual Desktop wiki!

**DRAFT MATERIAL - This page is being actively edited as of 6/28/22 8:20AM Eastern**

## **AVD Projects - The Keys to Success:**

So, you've been tasked with firing up AVD for your Organization.  As with all things Azure, success in AVD is in planning, not in clicking boxes in the Azure Portal.  Success in AVD is driven by thoughtful, careful planning - the actual execution of building resources is comparatively trivial.  Do your work up front, carefully prepare your AVD environment, and you will be successful.  In EDU, we've found the following to be imperatives for success:

**1. Have clearly-defined objectives, put in AVD terms. ** [Don't say, well Duuhhhh... - this is more important than you know.]  Too many projects start with opening the Portal and clicking on stuff.  If you do that, you will fail.  To be successful, you want to both capture and then publish the Mandate for each AVD Use Case.  The use of the word "Mandate" is carefully chosen here - it implies that there is a Mission published by or for the Org that dictates what capabilities AVD will provide for what body of users by which date, who will build it, and how it will enable the institution.

To help with gathering requirements, use this Use Case documentation template:
<html xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=PowerPoint.Slide>
<meta name=Generator content="Microsoft PowerPoint 15">
<style>
<!--tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
td
	{padding-top:1.0px;
	padding-right:1.0px;
	padding-left:1.0px;
	mso-ignore:padding;
	color:windowtext;
	font-size:18.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;}
.oa1
	{border-top:1.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:3.0pt solid white;
	border-left:1.0pt solid white;
	background:#4472C4;
	mso-pattern:auto none;
	vertical-align:top;
	padding-left:.86pt;
	padding-top:.86pt;
	padding-right:.86pt;}
.oa2
	{border-top:1.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:3.0pt solid white;
	border-left:1.0pt solid white;
	background:#4472C4;
	mso-pattern:auto none;
	vertical-align:top;
	padding-bottom:2.29pt;
	padding-left:3.44pt;
	padding-top:2.29pt;
	padding-right:3.44pt;}
.oa3
	{border-top:3.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:1.0pt solid white;
	border-left:1.0pt solid white;
	background:#4472C4;
	mso-pattern:auto none;
	vertical-align:top;
	padding-left:.86pt;
	padding-top:.86pt;
	padding-right:.86pt;}
.oa4
	{border-top:3.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:1.0pt solid white;
	border-left:1.0pt solid white;
	background:#CFD5EA;
	mso-pattern:auto none;
	vertical-align:top;
	padding-bottom:2.29pt;
	padding-left:3.44pt;
	padding-top:2.29pt;
	padding-right:3.44pt;}
.oa5
	{border:1.0pt solid white;
	background:#4472C4;
	mso-pattern:auto none;
	vertical-align:top;
	padding-left:.86pt;
	padding-top:.86pt;
	padding-right:.86pt;}
.oa6
	{border:1.0pt solid white;
	background:#E9EBF5;
	mso-pattern:auto none;
	vertical-align:top;
	padding-bottom:2.29pt;
	padding-left:3.44pt;
	padding-top:2.29pt;
	padding-right:3.44pt;}
.oa7
	{vertical-align:top;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa8
	{border:1.0pt solid white;
	background:#CFD5EA;
	mso-pattern:auto none;
	vertical-align:top;
	padding-bottom:2.29pt;
	padding-left:3.44pt;
	padding-top:2.29pt;
	padding-right:3.44pt;}
.oa9
	{vertical-align:top;
	padding-left:.86pt;
	padding-top:.86pt;
	padding-right:.86pt;}
-->
</style>
</head>

<body>
<!--StartFragment-->



  | Solution Required | Client Answer/Feedback
-- | -- | --
Mandate / Mission Overview | What's   the overall Mandate - what kind of results are you looking for in what time   frame and for what User community?  (example:   Enable 400 Engineering students to access a Windows 10 VM running 3 apps   requiring a GPU by beginning of fall semester) |  
Usage Patterns | Are   you seeking VDI for training, classwork, or labs that will require discrete   stop/start and/or weekly availability requirements set via a Quota system? (e.g.,   VMs only must run while the lab is in session and/or be available x hours per   week) |  
Will   the users need access to the VDI solution 24x7?  If not, how many hours per month will the   users need access? |  
Is   this need semester-driven or year-round?    Would the VM(s) be running 24x7x365 (even over breaks) or only during   semesters? |  
Management | What   tools do you use to monitor and/or update Windows client systems today (Config   Manager/Endpoint Manager/Intune?)?    Do you want to continue to use those tools to keep AVD systems   up-to-date as well? |  
In   a perfect world, would you want to delegate start/stop/reset of VMs that   support classes/labs to faculty members or lower-tier support staff? |  
Licensing | Do you currently have an Azure   Enrollment/Annual Commit or Paygo? |  
Regulatory | Does   this solution need to meet specific regulatory requirements (HIPAA, HITECH,   CPI, CUI, GDPR, COPPA, etc.)? |  
How   do you assess Compliance with regulatory requirements?  Does this VDI solution need to   complement/support? |  
Technical Details – VDI Solution   Demands | What operating systems will access this   VDI environment (MacOS, Windows 8/10/11, Linux, etc.)?  Are these endpoints managed by your IT   staff? |  
What OS is required in the VDI solution   to support your Applications (Linux Distro?    Windows 10/11?  Windows   Server?  Windows 7?) |  
Is form factor for accessing the   desktop a consideration? Mobile versus Tablet versus PC style? |  
Do you need to run multiple desktop   environments that are air gapped or different from each other? (contract   obligations or compliance mandated) |  
Are you thinking individually assigned   VMs (each users gets their own, personal VM) or are you thinking each VM   would have many concurrent users for higher scale/cost efficiency?   •Individual   (1:1) VMs typically are offered where the end-user needs admin rights to do   their work and they do not want anyone else installing or configuring their   VM (greater autonomy)   •Multi-user   VMs are typically offered where end users do NOT have admin rights and cannot   change their compute environment for fear of impact others on the multi-user   system (greater centralized control) |  



<!--EndFragment-->
</body>

</html>
<html xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=PowerPoint.Slide>
<meta name=Generator content="Microsoft PowerPoint 15">
<style>
<!--tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
td
	{padding-top:1.0px;
	padding-right:1.0px;
	padding-left:1.0px;
	mso-ignore:padding;
	color:windowtext;
	font-size:18.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;}
.oa1
	{border-top:1.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:3.0pt solid white;
	border-left:1.0pt solid white;
	background:#4472C4;
	mso-pattern:auto none;
	vertical-align:top;
	padding-left:.86pt;
	padding-top:.86pt;
	padding-right:.86pt;}
.oa2
	{border-top:1.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:3.0pt solid white;
	border-left:1.0pt solid white;
	background:#4472C4;
	mso-pattern:auto none;
	vertical-align:top;
	padding-bottom:2.29pt;
	padding-left:3.44pt;
	padding-top:2.29pt;
	padding-right:3.44pt;}
.oa3
	{border-top:3.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:1.0pt solid white;
	border-left:1.0pt solid white;
	background:#4472C4;
	mso-pattern:auto none;
	vertical-align:top;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa4
	{border-top:3.0pt solid white;
	border-right:1.0pt solid white;
	border-bottom:1.0pt solid white;
	border-left:1.0pt solid white;
	background:#CFD5EA;
	mso-pattern:auto none;
	vertical-align:top;
	padding-bottom:2.29pt;
	padding-left:3.44pt;
	padding-top:2.29pt;
	padding-right:3.44pt;}
.oa5
	{vertical-align:top;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa6
	{border:1.0pt solid white;
	background:#E9EBF5;
	mso-pattern:auto none;
	vertical-align:top;
	padding-bottom:2.29pt;
	padding-left:3.44pt;
	padding-top:2.29pt;
	padding-right:3.44pt;}
.oa7
	{border:1.0pt solid white;
	background:#CFD5EA;
	mso-pattern:auto none;
	vertical-align:top;
	padding-bottom:2.29pt;
	padding-left:3.44pt;
	padding-top:2.29pt;
	padding-right:3.44pt;}
.oa8
	{border:1.0pt solid white;
	background:#4472C4;
	mso-pattern:auto none;
	vertical-align:top;
	padding-left:.86pt;
	padding-top:.86pt;
	padding-right:.86pt;}
.oa9
	{vertical-align:top;
	padding-left:.86pt;
	padding-top:.86pt;
	padding-right:.86pt;}
-->
</style>
</head>

<body>
<!--StartFragment-->



  | Solution Required | Client Answer/Feedback
-- | -- | --
Technical Details –  Application Specifics | What Applications will be accessed by   your Users in this VDI solution?   •ISV-developed   •SaaS   •Custom   •Antivirus   •O365   / Office Version |  
Do you run Teams or Teams Voice or have   future plans to implement? |  
Do   any of these applications require a GPU?    Keywords:   Nvidia, AMD |  
Do   any of these applications require access to a Licensing Server and/or   cloud-based Licensing service? |  
What   External and Internal Security software solutions do you operate? |  
Do   you want to publish a full desktop to your end-users or just the Apps   themselves? |  
Technical Details – Customer Azure Footprint | Do   you currently leverage a Desktop delivery solution (Citrix/VMware Horizon/   Terminal Services/RDS)? |  
What Use Cases are you supporting in   Azure today? / What does your existing Azure footprint look like today? |  
Technical Details –  Networking | When   a system accesses the Internet from on-prem or in the cloud, what   firewalls/proxies/monitoring need to be traversed?  Does this solution need to use a similar   access solution? |  
Do   you have ExpressRoute or S-S VPN (what is the line speed/provider)? |  
Do   you have a wireless environment? Is it PKI locked down? Wireless WAN? 5G? |  
Budget | Do you have a budget pre-approved? Do   you have an existing Azure calculator for this solution that you are willing   to share, maybe from another vendor? |  
Authorization | Will you be the PoC that has   authorization to sign off on an engagement or do you need to escalate for   approval? |  
Need | Is this a priority project for the   organization or just an information and experience building exercise? |  
Timeline | What is the timeline for this project?   Timeline for Production deployment if PoC is successful? |  



<!--EndFragment-->
</body>

</html>


2. 

