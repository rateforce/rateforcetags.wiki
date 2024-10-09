Welcome to RC3 Request node list


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ADMIN/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ADMIN/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">


Tag | Type | Description | Example
-- | -- | -- | --
ACORD |   | XML Version and details | Starting node
SignonRq |   | Password and login credentials for authentication | Container Node
SignonPswd |   | Password and login credentials for authentication | Container Node
CustId |   | Customer identification details. | Container Node
SPName | text | Service provider name | asp.com
CustLoginId | text | Customer login ID | 20143142
CustPswd |   | Password details | Container Node
EncryptionTypeCd | text | Encryption Type code, Here None | None
Pswd | text | Rateforce password to generate Policy number | 7C46EF67-3451-4780-8DDF-48237926989F
InsuranceSvcRq |   | It is used to pass insurance request, let’s take dive on each   child node | Container Node
RqUID | text | It'll be same Id which we passed in RC2 and RC1 request | c432cce5-63b4-4b21-b7c0-41c696ba56ba
PersAutoPolicyQuoteInqRq |   |   | Container Node
PersPolicy |   | Policy information | Container Node
PaymentOption | text | Code for the Seleted payment plan | 95
DepositAmt |   |   | Container Node
Amt | decimal | This tag is used to pass to inform what customer paid to RF as   downpayment, if customer paid extra money then original down, the difference   amount will be managed on their upcoming installments | 333.89



</body>

</html>
