Welcode to Rate call two request tags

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
  |   |   |  
SPName | Static value | Service provider name | <SPName>asp.com</SPName>
CustLoginId | Static value | Customer Login ID | <CustLoginId>20143142</CustLoginId>
EncryptionTypeCd | Static value | Encrypted  type password,Pass None | <EncryptionTypeCd>None</EncryptionTypeCd>
ClientDt | Date | Client requested date and time,We pass current EST date and yyyy/mm/dd   format | <ClientDt>2024-09-19</ClientDt>
CustLangPref | Static value | Preferred language for the customer | <CustLangPref>eN-US</CustLangPref>
Org | Static value | Organization name | <Org>Aspire General Insurance</Org>
Name | Static value | Application name | <Name>Aspire Agency Portal Rate</Name>
Version | Static value | Application version | <Version>7.0</Version>
com.asp_Method |   | Custom method for the client application | <com.asp_Method>RC2</com.asp_Method>
RqUID | Static value | We pass request Id in this node. This will be unique on each RC request,   and this will be the same Across the RC2 and RC3 request if customer go with   this rate call request plan. This must be unique, and RF will provide unique   request ID on each rate call 1 request so, this will be use communicate   across the RC2 and RC3 request. | <RqUID>180f5edb-ff48-4343-b056-c527295204f7</RqUID>
com.asp_VendorQuoteNumber | Static value | Pass Rateforce quoteID  for reference | <com.asp_VendorQuoteNumber>325625</com.asp_VendorQuoteNumber>
PersAutoPolicyQuoteInqRq/RqUID | Static value | Same as above- RqUID | <RqUID>180f5edb-ff48-4343-b056-c527295204f7</RqUID>
TransactionRequestDt | Date | Pass request date and time to rater for transaction | <TransactionRequestDt>09/19/2024 08:56:46   AM</TransactionRequestDt>
TransactionEffectiveDt | Date | Pass effective date and time for requested policy. Effective date must be   current date or future date, not allow past date | <TransactionEffectiveDt>2024-09-19</TransactionEffectiveDt>
CurCd | Text | Pass the currency code. Here we pass "USD" static value | <CurCd>USD</CurCd>
AddrTypeCd | Text | Pass address type (e.g - StreetAddress,MailingAddress) | <AddrTypeCd>StreetAddress</AddrTypeCd>
Addr1 | Text | Pass street address | <Addr1>508 E Bellevue RD</Addr1>
Addr2 | Text | Pass Apt/Suite name |  
City | Text | City name | <City>Atwater</City>
StateProvCd | Text | State code | <StateProvCd>CA</StateProvCd>
PostalCode | number | Postal code | <PostalCode>95301</PostalCode>
AgencyId | int | Agency ID | <AgencyId>20143142</AgencyId>
ContractNumber | number | Producer contract number | <ContractNumber>888</ContractNumber>
GeneralPartyInfo/AddrTypeCd | Text | Pass address type  (e.g -   StreetAddress,MailingAddress) | <AddrTypeCd>StreetAddress</AddrTypeCd>
GeneralPartyInfo/Addr1 | Text | Pass street address | <Addr1>6581 Putney Rd s</Addr1>
GeneralPartyInfo/City | Text | City name | <City>Arcadia</City>
GeneralPartyInfo/StateProvCd | Text | State code | <StateProvCd>MI</StateProvCd>
GeneralPartyInfo/PostalCode | number | Postal code | <PostalCode>49613</PostalCode>
GeneralPartyInfo/County | Text | Country name | <County>Arcadia CDP</County>
GeneralPartyInfo/AddrTypeCd | Text | Pass address type (e.g - StreetAddress,MailingAddress) | <AddrTypeCd>MailingAddress</AddrTypeCd>
GeneralPartyInfo/Addr1 | Text | Pass mailing address | <Addr1>6581 Putney Rd </Addr1>
GeneralPartyInfo/City | Text | City name | <City>Arcadia</City>
GeneralPartyInfo/StateProvCd | Text | State code | <StateProvCd>MI</StateProvCd>
GeneralPartyInfo/PostalCode | number | Postal code | <PostalCode>49613</PostalCode>
Surname | Text | Insure surname | <Surname>Test</Surname>
GivenName | Text | Insure name | <GivenName>Test</GivenName>
PhoneTypeCd | number | Type of phone - Pass "Cell" or "Home" | <PhoneTypeCd>Cell</PhoneTypeCd> /  <PhoneTypeCd>Home</PhoneTypeCd>
CommunicationUseCd | Text | Phone type for use for communication - Pass "Cell" and   "Home" | <CommunicationUseCd>Cell</CommunicationUseCd> /   <PhoneTypeCd>Home</PhoneTypeCd>
PhoneNumber | number | Phone number | <PhoneNumber>7689607869</PhoneNumber>
EmailAddr |   | Email address | <EmailAddr>test19@test.com</EmailAddr>
InsuredOrPrincipalRoleCd | Text | Specifies role is insured or other role | <InsuredOrPrincipalRoleCd>Insured</InsuredOrPrincipalRoleCd>
GenderCd |   | Gender -  A single-character   representation the gender.Pass M   or F (M for Male , F   for Female) | <GenderCd>M</GenderCd>
BirthDt | Date | Date of birth - Pass in yyyy/mm/dd format | <BirthDt>1976-02-07</BirthDt>
LOBCd | Text | Pass Line of business code, Here we pass "AUTOP" (Auto Policy) | <LOBCd>AUTOP</LOBCd>
LOBSubCd | Text | Pass Line of business Sub-code,Here we pass "NSTD"   (Non-standard). | <LOBSubCd>NSTD</LOBSubCd>
EffectiveDt | Date | Start date of the contract. It must be current date or future date,not   allow past date.Format- yyyy/mm/dd | <EffectiveDt>2024-09-19</EffectiveDt>
ExpirationDt | Date | End date of the contract.Format - yyyy/mm/dd | <ExpirationDt>2025-03-19</ExpirationDt>
StartTime | Date | Exact start date and time of the contract | <StartTime>09/19/2024 08:55:24 AM</StartTime>
EndTime | Date | Exact end date and time of the contract | <EndTime>03/19/2025 08:55:24 AM</EndTime>
NumUnits | int | Number of unit for the contract term | <NumUnits>6</NumUnits>
QuestionAnswer |   | QuestionAnswer (we pass   question code and answer, here's the list of questions and their codes | QuestionAnswer
QuestionCd | Text | Question : Have you identified   all household members age 14 or older, including but not limited to   spouse(s), roommate(s), children, children away from home whether at school   or in the military, family members and wards been listed as potential drivers   or residents? (It is unacceptable to not list all members of your household   who are age 14 or older as they may cause a premium increase or a declination   of coverage. The listing of all members of your household age 14 or older is   a condition precedent to binding coverage.) | <QuestionCd>UN1</QuestionCd>
YesNoCd | Text | Yes | <YesNoCd>Yes</YesNoCd>
QuestionCd | Text | Question : Are there any   vehicles used for racing or delivery, such as pizza, newspaper delivery or   transportation services such as Uber or Lyft? | <QuestionCd>UN2</QuestionCd>
YesNoCd | Text | It allows Yes and No | <YesNoCd>NO</YesNoCd>
QuestionCd | Text | Question : Is the named   insured or spouse the registered owner of all vehicles on the policy? | <QuestionCd>UN3</QuestionCd>
YesNoCd | Text | It allows Yes and No | <YesNoCd>Yes</YesNoCd>
QuestionCd | Text | Question : Are any vehicles   used in your business or occupation? Coverage is void during business or   artisan use unless such use is indicated. | <QuestionCd>UN4</QuestionCd>
YesNoCd | Text | It allows Yes and No | <YesNoCd>NO</YesNoCd>
QuestionCd | Text | Question : Do you or your   spouse currently have a suspended, expired or revoked license? | <QuestionCd>UN5</QuestionCd>
YesNoCd | Text | It allows Yes and No | <YesNoCd>NO</YesNoCd>
QuestionCd | Text | Question : Do any other rated   household members, currently have a suspended, expired or revoked license? | <QuestionCd>UN6</QuestionCd>
YesNoCd | Text | It allows Yes and No | <YesNoCd>NO</YesNoCd>
QuestionCd | Text | Question : Has your driver’s   license been suspended or revoked at any time in the last three (3) years? | <QuestionCd>UN7</QuestionCd>
YesNoCd | Text | It allows Yes and No | <YesNoCd>NO</YesNoCd>
QuestionCd | Text | Question : In the past three   (3) years have you or any rated household members been guilty of a felony   with a motor vehicle? | <QuestionCd>UN8</QuestionCd>
YesNoCd | Text | It allows Yes and No | <YesNoCd>NO</YesNoCd>
QuestionCd | Text | Question : In the past three   (3) years have you or any rated household members been guilty of driving   under the influence of drugs or alcohol? | <QuestionCd>UN9</QuestionCd>
YesNoCd | Text | It allows Yes and No | <YesNoCd>NO</YesNoCd>
QuestionCd | Text | Question : In the past three   (3) years have you or any household members been guilty of leaving the scene   of an accident? | <QuestionCd>UN10</QuestionCd>
YesNoCd | Text | It allows Yes and No | <YesNoCd>NO</YesNoCd>
QuestionCd | Text | Question : In the past three   (3) years have you or any rated household members been guilty of reckless   driving? | <QuestionCd>UN11</QuestionCd>
YesNoCd | Text | It allows Yes and No | <YesNoCd>NO</YesNoCd>
QuestionCd | Text | Question : In the past three   (3) years have you or any rated household members been involved in more than   one accident where you were more than fifty percent (50%) at fault? | <QuestionCd>UN13</QuestionCd>
YesNoCd | Text | It allows Yes and No | <YesNoCd>NO</YesNoCd>
QuestionCd | Text | Question : Have you been   denied a claim for over $1,000.00 due to fraud on your part in the past five   (5) years? | <QuestionCd>UN14</QuestionCd>
YesNoCd | Text | It allows Yes and No | <YesNoCd>NO</YesNoCd>
QuestionCd | Text | Question : By accepting The   USA Underwriters Insurance Electronic Document Disclosure Agreement, you   consent and agree that we may provide certain disclosures and notices to you   in electronic form, in lieu of paper form. You retain the right to withdraw your   consent for electronic delivery. You may withdraw your consent at any time by   giving us at least ten (10) days prior notice. Contact us by phone or by   mail. Once you have withdrawn your consent, we will then discontinue the   online document service for the account and paper documents and notices will   be resumed. The cancellation of Online E-Documents in no way affects the   validity or legal effect of all Online E-Document and disclosures which have   been previously delivered electronically under the Online E-Document Service. | <QuestionCd>UN15</QuestionCd>
YesNoCd | Text |   | <YesNoCd>Yes</YesNoCd>
QuestionCd | Text | Question : Has the driver’s   license(s) of any household members been suspended or revoked at any time in   the last three (3) years? | <QuestionCd>UN17</QuestionCd>
YesNoCd | Text |   | <YesNoCd>NO</YesNoCd>
UnitMeasurementCd | Text | Unit of measurement for duration. Here pass MON means Month | <UnitMeasurementCd>MON</UnitMeasurementCd>
OtherInsuranceWithCompanyCd |   | Specifies whether the insured have a other insurance policies with the   same company.Here Pass Yes or No | <OtherInsuranceWithCompanyCd>No</OtherInsuranceWithCompanyCd>
LengthTimeCurrentAddr/DurationPeriod/NumUnits | number | Number of units for the duration | <NumUnits>0</NumUnits>
LengthTimeCurrentAddr/DurationPeriod/UnitMeasurementCd | Text | Unit measurement for duration  -   MON means Month | <UnitMeasurementCd>MON</UnitMeasurementCd>
PersAutoLineBusiness/LOBCd | Text | Pass Line of business code, Here we pass "AUTOP" (Auto Policy) | <LOBCd>AUTOP</LOBCd>
PersAutoLineBusiness/LOBSubCd | Text | Pass Line of business Sub-code,Here we pass "NSTD"   (Non-standard). | <LOBSubCd>NSTD</LOBSubCd>
DriverInfo/PersonInfo/GenderCd |   | Driver gender -  A single-character   representation of the gender of the driver. Pass M or F (M   for Male , F for Female) | <GenderCd>M</GenderCd>
DriverInfo/PersonInfo/BirthDt | Date | Driver date of birth. Format - yyyy/mm/dd | <BirthDt>1976-02-07</BirthDt>
DriverInfo/NumUnits | int | Number of unit | <NumUnits>0</NumUnits>
DriverInfo/UnitMeasurementCd | Text | Unit of measurement  - MON means Month | <UnitMeasurementCd>MON</UnitMeasurementCd>
MaritalStatusCd |   | Marital status of driver. A single-character representation of the   marital status of the driver. S   - Single,M - Married,SE - Separated | <MaritalStatusCd>S</MaritalStatusCd>
DriversLicenseNumber |   | Driver's license number | <DriversLicenseNumber>m123456654321</DriversLicenseNumber>
LicensedDt | Date | Driver's license date.Format - yyyy/mm/dd | <LicensedDt>1992-02-07</LicensedDt>
LicenseClassCd | Text | Driver's license status. (e.g - Active) | <LicenseClassCd>Active</LicenseClassCd>
DriversLicense/StateProvCd |   | State code where the license was   issued. (e.g MI for Michigan) | <StateProvCd>MI</StateProvCd>
LicenseTypeCd | Text | Type of license | <LicenseTypeCd>Driver</LicenseTypeCd>
LicenseStatusCd | Text | Currunt status of license. (e.g - Active) | <LicenseStatusCd>Active</LicenseStatusCd>
License / StateProvCd |   | State code where the license was   issued. MI for Michigan | <StateProvCd>MI</StateProvCd>
License/LicensedDt | date | First issued license date.Format -   yyyy/mm/dd | <LicensedDt>1992-02-07</LicensedDt>
License/LicenseClassCd | Text | Class or category of the license.   (e.g - Active) | <LicenseClassCd>Active</LicenseClassCd>
DriverRelationshipToApplicantCd |   | Define relationship between driver and applicant.(e.g - IN for Insure) | <DriverRelationshipToApplicantCd>IN</DriverRelationshipToApplicantCd>
GoodStudentCd |   | Driver is good student or not. A   single-character representation the driver is good student or not. N for NO,Y   for YES | <GoodStudentCd>N</GoodStudentCd>
RatedTotalMonthsLicensed | int | Total months of license.Pass number of month | <RatedTotalMonthsLicensed>0</RatedTotalMonthsLicensed>
DistantStudentInd |   |   | <DistantStudentInd>0</DistantStudentInd>
com.asp_TotalPoints | int | Total violation points.Pass number | <com.asp_TotalPoints>0</com.asp_TotalPoints>
com.asp_WorkLossWaiver |   | Driver is Work Loss Waiver or not. Pass 0 or 1 (0 define   false,1 define true) | <com.asp_WorkLossWaiver>0</com.asp_WorkLossWaiver>
com.asp_PIPExclusion |   | Define driver have a Proof of Prior Insurance or not. Pass 0   or 1 (0 define false,1 define true) | <com.asp_PIPExclusion>0</com.asp_PIPExclusion>
Manufacturer |   | Vehicle's manufacturer name | <Manufacturer>INFINITI</Manufacturer>
Model |   | Vehicle's model name | <Model>I30 BASE/I30T</Model>
ModelYear |   | Vehicle's model year | <ModelYear>1998</ModelYear>
Amt | int | Cost of the vehicle when new (e.g -0) | <Amt>0</Amt>
EstimatedAnnualDistance / NumUnits | int | Vehicle's annual distance number of unit. Pass number(e.g -3999) | <NumUnits>3999</NumUnits>
EstimatedAnnualDistance   /UnitMeasurementCd | Text | Vehicle's unit of measurement code (e.g -Miles) | <UnitMeasurementCd>Miles</UnitMeasurementCd>
LeasedVehInd |   | Indicates if the vehicle is leased.Pass 0 or 1 (0 for No,1 for yes) | <LeasedVehInd>0</LeasedVehInd>
NumCylinders | int | Number of engine cylinders.Pass number | <NumCylinders>4</NumCylinders>
VehIdentificationNumber |   | Vehicle's unique identification number (VIN) | <VehIdentificationNumber>JNKCA21A1WT631696</VehIdentificationNumber>
DaytimeRunningLightInd |   |   | <DaytimeRunningLightInd>0</DaytimeRunningLightInd>
GaragingCd |   | Indicates where the vehicle is garaged.(e.g - N for No) | <GaragingCd>N</GaragingCd>
DistanceOneWay/NumUnits |   | One way distance driver number of unit. Pass number | <NumUnits>11</NumUnits>
DistanceOneWay/UnitMeasurementCd |   | One way distance code. (e.g - SMI) | <UnitMeasurementCd>SMI</UnitMeasurementCd>
OdometerReading / NumUnits | int | Current odometer reading number of unit.Pass number | <NumUnits>0</NumUnits>
OdometerReading / UnitMeasurementCd |   | Current odometer reading measurement code (e.g -Miles) | <UnitMeasurementCd>Miles</UnitMeasurementCd>
SalvagedInd |   | Indicates if the vehicle is salvaged. N for No | <SalvagedInd>N</SalvagedInd>
CoverageCd | Text | Define Bodily injury coverage Code | <CoverageCd>BI</CoverageCd>
CoverageDesc | Text | BI coverage description name | <CoverageDesc>Liability BI</CoverageDesc>
FormatInteger | int | BI coverage value for PerPerson,   It only Accept $50,000 and $250,000 in per person limit | <FormatInteger>50000</FormatInteger>
LimitAppliesToCd | Text | Define limit applies on Per person Code | <LimitAppliesToCd>PerPerson</LimitAppliesToCd>
FormatInteger | int | BI coverage value for Per   Accident, It only Accept $100,000 and $500,000 in Per Accident limit | <FormatInteger>100000</FormatInteger>
LimitAppliesToCd | Text | Define limit applies on Per Accident Code | <LimitAppliesToCd>PerAcc</LimitAppliesToCd>
com.asp_VehSymbol |   | We're passing static value each time since it was requirement from aspire | <com.asp_VehSymbol>21</com.asp_VehSymbol>
Coverage/CoverageCd | Text | Define Property Damage Coverage Code | <CoverageCd>PD</CoverageCd>
Coverage/CoverageDesc | Text | PD coverage description name | <CoverageDesc>Liability PD</CoverageDesc>
Coverage/FormatInteger | int | PD coverage  value, it   only accepts $10,000, $50,000 and $100,000 | <FormatInteger>10000</FormatInteger>
Coverage/LimitAppliesToCd | Text | Define Limit applies on Per accident Code | <LimitAppliesToCd>PerAcc</LimitAppliesToCd>
Coverage/CoverageCd | Text | Define Personal Injury Protection coverage code | <CoverageCd>PIP</CoverageCd>
Coverage/CoverageDesc | Text | PIP Exp(Extended expense protection) coverage description name | <CoverageDesc>PIP_ExE</CoverageDesc>
Coverage/Option/OptionCd | Text | In the case of unlimited or PIP Excluded,when it's unlimited PIP it   contains Option code to identify it's unlimied PIP Limit. In this of excluded   driver Pass "Exclusion" as Option Code | <OptionCd>Unlimited</OptionCd>
Coverage/Option/OptionValue | int | In the case of unlimited, it contains Option Value 1 as Unlimited PIP, or   In case of option 4 PIP excluded pass count of total driver which needs to be   excluded from PIP | <OptionValue>1</OptionValue>
Limit/FormatInteger | int | It shows PIP selected limits it accepts, 0 for Unlimtied Option and No   PIP, $500000,$250000,$50000 | <FormatInteger>250000</FormatInteger>
Deductible/FormatInteger | int | it only accepts limit $300,$1000,$5000 and $10000 | <FormatInteger>300</FormatInteger>
Coverage/CoverageCd | Text | Define Primary Personal Injury Protection coverage type code | <CoverageCd>PIP</CoverageCd>
Coverage/CoverageDesc | Text | Define Primary protection for PIP coverage Type description name | <CoverageDesc>PIP_Primary</CoverageDesc>
Coverage/CoverageCd | Text | Define Attendant Care Rider | <CoverageCd>AC</CoverageCd>
Coverage/CoverageDesc | Text | We're passing same coverage description as we're passing on   PIP | <CoverageDesc>PIP_ExE</CoverageDesc>
Coverage/FormatInteger | int | AC coverage  value,   We're passing same PIP value on AC coverage value | <FormatInteger>250000</FormatInteger>
Coverage/CoverageCd | Text | Define Personal Property Insurance coverage | <CoverageCd>PPI</CoverageCd>
Coverage/CoverageDesc | Text | Define Coverage for personal property insurance coverage description name | <CoverageDesc>PPI</CoverageDesc>
Coverage/FormatInteger | int | PPI coverage limit is   Maximum  $1,000,000. | <FormatInteger>1000000</FormatInteger>
Coverage/CoverageCd | Text | Define Uninsured Motorist Liability coverage Code | <CoverageCd>UMBI</CoverageCd>
Coverage/CoverageDesc | Text | Uninsured Motorist Liability coverage description name | <CoverageDesc>Uninsured Motorist Liability   Coverage</CoverageDesc>
Coverage/FormatInteger | int | UMBI coverage value for PerPerson, It only Accept $50,000, $100,000,   $250,000 an $20,000 in per person limit | <FormatInteger>50000</FormatInteger>
Coverage/LimitAppliesToCd | Text | Define limit applies on Per person Code | <LimitAppliesToCd>PerPerson</LimitAppliesToCd>
Coverage/FormatInteger | int | UMBI coverage value for Per Accident, It only Accept $100,000, $300,000 , $500,000 and $40,000 in Per Accident limit | <FormatInteger>100000</FormatInteger>
com.asp_VehSymbol |   | We're passing static value each time since it was requirement from aspire | <com.asp_VehSymbol>21</com.asp_VehSymbol>
LimitAppliesToCd | Text | Define limit applies on Per Accident Code | <LimitAppliesToCd>PerAcc</LimitAppliesToCd>
Coverage/CoverageCd | Text | Define Limited Property Damage Liability | <CoverageCd>LPD</CoverageCd>
Coverage/CoverageDesc | Text | LPD coverage description name | <CoverageDesc>Liability PD</CoverageDesc>
Coverage/FormatInteger | int | LPD coverage  value, it   only accepts 0 and $3000 | <FormatInteger>3000</FormatInteger>
Coverage/LimitAppliesToCd | Text | Define Limit applies PD Each Occ | <LimitAppliesToCd>PDEachOcc</LimitAppliesToCd>
com.asp_IsTurbo |   | Indicates if the vehicle have a turbocharger.Pass 0 or 1 (0 for No,1 for   yes) | <com.asp_IsTurbo>0</com.asp_IsTurbo>
VehUseCd |   | It  accepts PL,Co and BU code for vehicle use (PL-   Pleasure ,Co - Commute ,Bu - Business) | <VehUseCd>PL</VehUseCd>
com.asp_vinOverride |   | Define VIN is override or not. if 0 then not override,1 then   override | <com.asp_vinOverride>0</com.asp_vinOverride>
Location/AddrTypeCd | text | Pass address type (e.g - StreetAddress,MailingAddress) | <AddrTypeCd>StreetAddress</AddrTypeCd>
Location/Addr1 | text | Pass street address | <Addr1>6581 Putney Rd </Addr1>
Location/City | text | City name | <City>Arcadia</City>
Location/StateProvCd | text | State code | <StateProvCd>MI</StateProvCd>
Location/PostalCode | number | Postal code | <PostalCode>49613</PostalCode>
com.asp_OutsideCityLimits |   | The location is not outside city limits, current value is N Means No,   this can be Y if location is out side of city limits | <com.asp_OutsideCityLimits>N</com.asp_OutsideCityLimits>
com.asp_AreaIdentifier |   | The area is identified as Inkster city, this can be different from city   name, Like any lake side area, or any place on which area known by. | <com.asp_AreaIdentifier>Arcadia CDP</com.asp_AreaIdentifier>
com.asp_OverrideAddress |   | No override has been made to the address, If address is not verified by   auto verified system then agent can override it by making override check box   YES, then this value will be 1. Pass 0 or 1 | <com.asp_OverrideAddress>0</com.asp_OverrideAddress>
Location/AddrTypeCd | Text | Pass address type (e.g - StreetAddress,MailingAddress) | <AddrTypeCd>MailingAddress</AddrTypeCd>
Location/Addr1 | Text | Pass street address | <Addr1>6581 Putney Rd </Addr1>
Location/City | Text | City name | <City>Arcadia</City>
Location/StateProvCd | Text | State code | <StateProvCd>MI</StateProvCd>
Location/PostalCode | number | Postal code | <PostalCode>49613</PostalCode>
com.asp_OutsideCityLimits |   | The location is not outside city limits, current value is N Means No,   this can be Y if location is out side of city limits | <com.asp_OutsideCityLimits>N</com.asp_OutsideCityLimits>
com.asp_AreaIdentifier |   | The area is identified as Inkster city, this can be different from city   name, Like any lake side area, or any place on which area known by. | <com.asp_AreaIdentifier>Arcadia CDP</com.asp_AreaIdentifier>
com.asp_OverrideAddress |   | No override has been made to the address, If address is not verified by   auto verified system then agent can override it by making override check box   YES, then this value will be 1. Pass 0 or 1 | <com.asp_OverrideAddress>0</com.asp_OverrideAddress>
com.asp_PersonalInjuryProtection | Text | Define personal injury protection | <com.asp_PersonalInjuryProtection>PIP   Prim</com.asp_PersonalInjuryProtection>
com.asp_MiniTort |   | Indicates mini-tort coverage.Pass 0 or 1 (1 – Mini-tort coverage is   selected,0 - not selected) | <com.asp_MiniTort>1</com.asp_MiniTort>
com.asp_UMBI |   | Indicates uninsured motorist bodily injury coverage, Pass 0 or 1 (1 –   Uninsured motorist bodily injury coverage is selected,0 - not selected). | <com.asp_UMBI>1</com.asp_UMBI>
FeeName | Text | The name of the installment fee. | <FeeName>Installment Fee</FeeName>
FeeValue |   | Pass fee value. The fee applies to a six-payment plan. | <FeeValue>DM 6 Pay</FeeValue>
com.asp_DocumentDelivery | Text | Specifies the method of   document delivery, Documents are delivered electronically, Value will be   different if document sent differently like physically mail. | <com.asp_DocumentDelivery>eDoc</com.asp_DocumentDelivery>



</body>

</html>
