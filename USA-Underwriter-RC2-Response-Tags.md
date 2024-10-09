Welcome to RC2 Response tag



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
ACORD |   | This is the root element of the XML document and   contains all other nodes. The ACORD element is part of the ACORD XML standard, commonly used for   insurance-related transactions. |  
InsuranceSvcRq |   | This node represents a request for insurance service, It serves as a   container for specific insurance service request details. |  
PersAutoPolicyQuoteInqRq |   | It holds specific details regarding the quote request |  
com.asp_DocumentDelivery | text | this node specifies the method of document | eDoc
InsuranceSvcRs |   | This node represents the insurance service response containing all the   details requested. The response typically corresponds to a request for a   personal auto policy quote. |  
RqUID | text | A unique request identifier (c432cce5-63b4-4b21-b7c0-41c696ba56ba),   ensuring that this response is matched to a specific request. |  
PersAutoPolicyQuoteInqRs |   | Contains the details of the auto policy quote response |  
RqUID | text | Repeats the request identifier to link the response to the request |  
PersPolicy |   | Represents the policy information including payment options, fees, and   premium details. |  
PaymentOption |   | Contains payment plan and installment details |  
PaymentPlanCd | text | Code for the payment plan | 93
MethodPaymentCd | text | Payment method | CASH
Description | text | Describes the plan | e.g., "6-Month 8.69% Dn, 5 Install Online"
DownPaymentPct | decimal | Down payment percentage |  
NumPayments | int | Number of installments | 5
Term | int | Policy term in months | 6
Installment Information |   | Lists details for each installment, including |  
InstallmentAmt |   | The amount due for each installment |  
Amt | deicmal | The amount due for each installment |  
InstallmentNumber | int | Installment number | The installment sequence (from 0 to 5).
Fee |   | Contains various fees associated with each installment | FeeType="Installment Fee"
FeeType="Installment Fee" | deicmal | FeeType="Installment Fee" | 20
FeeType="MCCA Deficit Fee" | decimal | FeeType="MCCA Deficit Fee" | 1.74
FeeType="Roadside Membership   Fee" | decimal | FeeType="Roadside Membership Fee" | 20
Statutory Assessment Fee | decimal | Statutory Assessment Fee | 20.86
com.asp_DueDate |   | Due Date | 10/1/2024
The due date for each installment. | Date | Installment info | Installment 0: Amount = 172.50,   Due on 2024-10-01     Installment 1: Amount = 362.50, Due on 2024-10-02     Installment 2: Amount = 362.50, Due on 2024-11-02     Installment 3: Amount = 362.50, Due on 2024-12-02     Installment 4: Amount = 362.50, Due on 2025-01-02     Installment 5: Amount = 362.50, Due on 2025-02-02
TotalPremium | decimal | Total premium for the policy | 2485.00 USD
Additional   Premium Breakdown: |   |   |  
com.asp_Bi_50_Premium | decimal | Premium for BI 50 | 470 USD
com.asp_Bi_250_Premium | decimal | Premium for BI 250 | 898 USD
com.asp_rating | text | Represents rating and coverage information for each vehicle |  
vehicle   vehicle="Veh1" |   | This value is change as per number of vehicles in request like   "Veh1", "Veh2","Veh3" and   "Veh4". |  
coverages |   |   |  
<coverage code="bi"   premium="199"/> | text | BI (Bodily Injury): | Premium 199 USD
<coverage code="pd"   premium="17"/> | text | PD (Property Damage) | Premium 17 USD
<coverage code="pip"   premium="643"/> | text | PIP (Personal Injury Protection) | Premium 643 USD
<coverage code="ppi"   premium="49"/> | text | PPI (Property Protection Insurance): | Premium 49 USD
<coverage code="umbi"   premium="0"/> | text | Uninsured Motorist Bodily Injury (code umbi) | Premium $0 , It is not selected in coverages, so this value is 0
<coverage code="lpd"   premium="0"/> | text |   |  
<coverage code="coll"   premium="0"/> | text | Collision (code coll) | Premium $0 , It is not selected in coverages, so this value is 0
<coverage code="comp"   premium="0"/> | text | Comprehensive (code comp) | Premium $0 , It is not selected in coverages, so this value is 0
<coverage code="ac"   premium="0"/> | text | AC (Accident Coverage) | Premium $0 , It is not selected in coverages, so this value is 0 for this   vehicle
LOBCd |   | Line of Business Code,This code likely represents the Automobile Personal   line of business, indicating that the insurance policy is for a personal auto | AUTOP
ContractTerm | int | Contains details about the policy's contract term |  
EffectiveDt | Date | The policy's effective start date | 10/1/2024, This can be today date furutre date.
DurationPeriod | Date | From Effective date to Expiry Date |  
NumUnits | int | The duration of the contract | 6
UnitMeasurementCd |   | The unit of measurement is Months, meaning the policy term is 6 months   long. | MON
QuoteInfo |   | Provides details about the   insurance quote |  
QuotePreparedDt | Date | The date the quote was prepared | 10/1/2024, This is today date
Description | text | A URL provided for the quote, By which agent can go to Aspire portal and   redirect to quote information page after login on aspire portal. | https://www.aspireproducers.com/MI/Quotes/PreProcess/c432cce5-63b4-4b21-b7c0-41c696ba56ba
CompanysQuoteNumber | text | This is rater company's quoteId which they will return us in RC2 response   for reference | PQ5610130
PersAutoLineBusiness |   | Represents the personal auto line of business |  
PersDriver |   | Driver information | id="Drv1"
GeneralPartyInfo |   | General information about the person |  
NameInfo | text | Name information |  
PersonName | text | Name of the person |  
Surname | text | Last name of the driver | Almosawy
GivenName | text | First name of the driver | Mona
DriverInfo | text | Detailed driver information |  
PersonInfo | text | Personal details of the driver |  
GenderCd | text | Driver's gender | m: Male (though name is Mona), f: Female
BirthDt | Date | Driver’s date of birth | 6/5/1978
PersDriverInfo |   | Additional driver-related information |  
com.asp_TotalPoints | int | Traffic violation points | 0 points indicate no traffic violations
com.asp_WorkLossWaiver | text | Work loss waiver applied | 0: No work loss waiver applied, 1: Waiver applied
SeniorDriver |   | Senior driver status | 0: Not a senior driver, 1: Senior driver
PersVeh |   | Information about the vehicle | id="Veh1"
RatedDriverRef |   | Reference to rated driver | Drv1
ModelYear | int | Year of the vehicle model | 2013
FullTermAmt | Decimal | Total premium for the full term |  
Amt | Decimal | Full term amount | 908
MultiCarDiscountInd |   | Multi-car discount indicator | 1
Coverage |   | Information about a specific   coverage |  
CoverageCd |   | Coverage code | BI
CoverageDesc |   | Coverage description | Bodily Injury
Limit |   | Coverage limits |  
FormatInteger |   | Coverage limit in integer   format | 50000
LimitAppliesToCd |   | Specifies how the limit applies | PerPerson
FormatInteger |   | Coverage limit in integer   format | 100000
LimitAppliesToCd |   | Specifies how the limit applies | PerAcc
CurrentTermAmt |   | Current term amount for the   coverage | 199
CoverageCd |   | Coverage code | PD
CoverageDesc |   | Coverage description | Property Damage
Limit |   | Coverage limits |  
FormatText |   | Coverage limit in text format | 10,000
FormatInteger |   | Coverage limit in integer   format | 10000
LimitAppliesToCd |   | Specifies how the limit applies | PerAcc
CurrentTermAmt |   | Current term amount for the   coverage | 17
CoverageCd |   | Coverage code | PIP
CoverageDesc |   | Coverage description | PIP_ExE
Limit |   | Coverage limits |  
FormatInteger |   | Coverage limit in integer   format | 250000
LimitAppliesToCd |   | Specifies how the limit applies | PerAccident
CurrentTermAmt |   | Current term amount for the   coverage | 643
CoverageCd |   | Coverage code | PPI
CoverageDesc |   | Coverage description | Property Protection Insurance
Limit |   | Coverage limits |  
FormatText |   | Coverage limit in text format | 1,000,000
FormatInteger |   | Coverage limit in integer   format | 1000000
CurrentTermAmt |   | Current term amount for the   coverage | 49
CoverageCd |   | Coverage code | AC
CoverageDesc |   | Coverage description | Attendant Care Rider
Limit |   | Coverage limits |  
FormatText |   | Coverage limit in text format | No
CoverageCd |   | Coverage code | PIP
CoverageDesc |   | Coverage description | PIP_Prim
Deductible |   | Deductible amount | 300
com.asp_ProofOfPrior |   | Proof of prior coverage   indicator | 0
com.asp_Stability |   | Stability indicator | 0
com.asp_Renewal |   | Renewal indicator | 0
com.asp_PaidinFull |   | Paid in full indicator | 0
Surcharge |   | Surcharge indicator | 0



</body>

</html>
