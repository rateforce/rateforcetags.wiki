<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="ACORD">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="SignonRq">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="SignonPswd">
                <xs:complexType>
                  <xs:sequence>
                    <xs:element name="CustId">
                      <xs:complexType>
                        <xs:sequence>
                          <xs:element type="xs:string" name="SPName"/>
                          <xs:element type="xs:int" name="CustLoginId"/>
                        </xs:sequence>
                      </xs:complexType>
                    </xs:element>
                    <xs:element name="CustPswd">
                      <xs:complexType>
                        <xs:sequence>
                          <xs:element type="xs:string" name="EncryptionTypeCd"/>
                        </xs:sequence>
                      </xs:complexType>
                    </xs:element>
                  </xs:sequence>
                </xs:complexType>
              </xs:element>
              <xs:element type="xs:date" name="ClientDt"/>
              <xs:element type="xs:string" name="CustLangPref"/>
              <xs:element name="ClientApp">
                <xs:complexType>
                  <xs:sequence>
                    <xs:element type="xs:string" name="Org"/>
                    <xs:element type="xs:string" name="Name"/>
                    <xs:element type="xs:float" name="Version"/>
                    <xs:element type="xs:string" name="com.asp_Method"/>
                  </xs:sequence>
                </xs:complexType>
              </xs:element>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
        <xs:element name="InsuranceSvcRq">
          <xs:complexType>
            <xs:sequence>
              <xs:element type="xs:string" name="RqUID"/>
              <xs:element type="xs:int" name="com.asp_VendorQuoteNumber"/>
              <xs:element name="PersAutoPolicyQuoteInqRq">
                <xs:complexType>
                  <xs:sequence>
                    <xs:element type="xs:string" name="RqUID"/>
                    <xs:element type="xs:string" name="TransactionRequestDt"/>
                    <xs:element type="xs:date" name="TransactionEffectiveDt"/>
                    <xs:element type="xs:string" name="CurCd"/>
                    <xs:element name="Producer">
                      <xs:complexType>
                        <xs:sequence>
                          <xs:element name="GeneralPartyInfo">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element name="Addr">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element type="xs:string" name="AddrTypeCd"/>
                                      <xs:element type="xs:string" name="Addr1"/>
                                      <xs:element type="xs:string" name="Addr2"/>
                                      <xs:element type="xs:string" name="City"/>
                                      <xs:element type="xs:string" name="StateProvCd"/>
                                      <xs:element type="xs:int" name="PostalCode"/>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                              </xs:sequence>
                            </xs:complexType>
                          </xs:element>
                          <xs:element name="ItemIdInfo">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element type="xs:int" name="AgencyId"/>
                              </xs:sequence>
                            </xs:complexType>
                          </xs:element>
                          <xs:element name="ProducerInfo">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element type="xs:int" name="ContractNumber"/>
                              </xs:sequence>
                            </xs:complexType>
                          </xs:element>
                        </xs:sequence>
                      </xs:complexType>
                    </xs:element>
                    <xs:element name="InsuredOrPrincipal">
                      <xs:complexType>
                        <xs:sequence>
                          <xs:element name="GeneralPartyInfo">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element name="Addr" maxOccurs="unbounded" minOccurs="0">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element type="xs:string" name="AddrTypeCd"/>
                                      <xs:element type="xs:string" name="Addr1"/>
                                      <xs:element type="xs:string" name="City"/>
                                      <xs:element type="xs:string" name="StateProvCd"/>
                                      <xs:element type="xs:int" name="PostalCode"/>
                                      <xs:element type="xs:string" name="County"/>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                                <xs:element name="NameInfo">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element name="PersonName">
                                        <xs:complexType>
                                          <xs:sequence>
                                            <xs:element type="xs:string" name="Surname"/>
                                            <xs:element type="xs:string" name="GivenName"/>
                                          </xs:sequence>
                                        </xs:complexType>
                                      </xs:element>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                                <xs:element name="Communications">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element name="PhoneInfo" maxOccurs="unbounded" minOccurs="0">
                                        <xs:complexType>
                                          <xs:sequence>
                                            <xs:element type="xs:string" name="PhoneTypeCd"/>
                                            <xs:element type="xs:string" name="CommunicationUseCd"/>
                                            <xs:element type="xs:long" name="PhoneNumber"/>
                                          </xs:sequence>
                                        </xs:complexType>
                                      </xs:element>
                                      <xs:element name="EmailInfo">
                                        <xs:complexType>
                                          <xs:sequence>
                                            <xs:element type="xs:string" name="EmailAddr"/>
                                          </xs:sequence>
                                        </xs:complexType>
                                      </xs:element>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                              </xs:sequence>
                            </xs:complexType>
                          </xs:element>
                          <xs:element name="InsuredOrPrincipalInfo">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element type="xs:string" name="InsuredOrPrincipalRoleCd"/>
                                <xs:element name="PersonInfo">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element type="xs:string" name="GenderCd"/>
                                      <xs:element type="xs:date" name="BirthDt"/>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                              </xs:sequence>
                            </xs:complexType>
                          </xs:element>
                        </xs:sequence>
                      </xs:complexType>
                    </xs:element>
                    <xs:element name="PersPolicy">
                      <xs:complexType>
                        <xs:sequence>
                          <xs:element type="xs:string" name="PaymentOption"/>
                          <xs:element type="xs:string" name="LOBCd"/>
                          <xs:element type="xs:string" name="LOBSubCd"/>
                          <xs:element name="ContractTerm">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element type="xs:date" name="EffectiveDt"/>
                                <xs:element type="xs:date" name="ExpirationDt"/>
                                <xs:element type="xs:string" name="StartTime"/>
                                <xs:element type="xs:string" name="EndTime"/>
                                <xs:element name="DurationPeriod">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element type="xs:byte" name="NumUnits"/>
                                      <xs:element type="xs:string" name="UnitMeasurementCd"/>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                              </xs:sequence>
                            </xs:complexType>
                          </xs:element>
                          <xs:element type="xs:string" name="OtherInsuranceWithCompanyCd"/>
                          <xs:element name="PersApplicationInfo">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element name="LengthTimeCurrentAddr">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element name="DurationPeriod">
                                        <xs:complexType>
                                          <xs:sequence>
                                            <xs:element type="xs:byte" name="NumUnits"/>
                                            <xs:element type="xs:string" name="UnitMeasurementCd"/>
                                          </xs:sequence>
                                        </xs:complexType>
                                      </xs:element>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                              </xs:sequence>
                            </xs:complexType>
                          </xs:element>
                        </xs:sequence>
                      </xs:complexType>
                    </xs:element>
                    <xs:element name="PersAutoLineBusiness">
                      <xs:complexType>
                        <xs:sequence>
                          <xs:element type="xs:string" name="LOBCd"/>
                          <xs:element type="xs:string" name="LOBSubCd"/>
                          <xs:element name="PersDriver">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element name="GeneralPartyInfo">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element name="NameInfo">
                                        <xs:complexType>
                                          <xs:sequence>
                                            <xs:element name="PersonName">
                                              <xs:complexType>
                                                <xs:sequence>
                                                  <xs:element type="xs:string" name="Surname"/>
                                                  <xs:element type="xs:string" name="GivenName"/>
                                                </xs:sequence>
                                              </xs:complexType>
                                            </xs:element>
                                          </xs:sequence>
                                        </xs:complexType>
                                      </xs:element>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                                <xs:element name="DriverInfo">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element name="PersonInfo">
                                        <xs:complexType>
                                          <xs:sequence>
                                            <xs:element type="xs:string" name="GenderCd"/>
                                            <xs:element type="xs:date" name="BirthDt"/>
                                            <xs:element name="LengthTimeCurrentAddr">
                                              <xs:complexType>
                                                <xs:sequence>
                                                  <xs:element name="DurationPeriod">
                                                    <xs:complexType>
                                                      <xs:sequence>
                                                        <xs:element type="xs:byte" name="NumUnits"/>
                                                        <xs:element type="xs:string" name="UnitMeasurementCd"/>
                                                      </xs:sequence>
                                                    </xs:complexType>
                                                  </xs:element>
                                                </xs:sequence>
                                              </xs:complexType>
                                            </xs:element>
                                            <xs:element type="xs:string" name="MaritalStatusCd"/>
                                          </xs:sequence>
                                        </xs:complexType>
                                      </xs:element>
                                      <xs:element name="DriversLicense">
                                        <xs:complexType>
                                          <xs:sequence>
                                            <xs:element type="xs:string" name="DriversLicenseNumber"/>
                                            <xs:element type="xs:date" name="LicensedDt"/>
                                            <xs:element type="xs:string" name="LicenseClassCd"/>
                                            <xs:element type="xs:string" name="StateProvCd"/>
                                          </xs:sequence>
                                        </xs:complexType>
                                      </xs:element>
                                      <xs:element name="License">
                                        <xs:complexType>
                                          <xs:sequence>
                                            <xs:element type="xs:string" name="LicenseTypeCd"/>
                                            <xs:element type="xs:string" name="LicenseStatusCd"/>
                                            <xs:element type="xs:string" name="StateProvCd"/>
                                            <xs:element type="xs:date" name="LicensedDt"/>
                                            <xs:element type="xs:string" name="LicenseClassCd"/>
                                          </xs:sequence>
                                        </xs:complexType>
                                      </xs:element>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                                <xs:element name="PersDriverInfo">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element type="xs:string" name="DriverRelationshipToApplicantCd"/>
                                      <xs:element type="xs:byte" name="DriverTrainingInd"/>
                                      <xs:element type="xs:string" name="GoodStudentCd"/>
                                      <xs:element type="xs:string" name="DriverTypeCd"/>
                                      <xs:element type="xs:byte" name="RatedTotalMonthsLicensed"/>
                                      <xs:element type="xs:byte" name="DistantStudentInd"/>
                                      <xs:element type="xs:byte" name="com.asp_TotalPoints"/>
                                      <xs:element type="xs:byte" name="com.asp_WorkLossWaiver"/>
                                      <xs:element type="xs:byte" name="com.asp_PIPExclusion"/>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                              </xs:sequence>
                              <xs:attribute type="xs:string" name="id"/>
                            </xs:complexType>
                          </xs:element>
                          <xs:element name="PersVeh">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element type="xs:string" name="Manufacturer"/>
                                <xs:element type="xs:string" name="Model"/>
                                <xs:element type="xs:short" name="ModelYear"/>
                                <xs:element name="CostNewAmt">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element type="xs:byte" name="Amt"/>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                                <xs:element name="EstimatedAnnualDistance">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element type="xs:short" name="NumUnits"/>
                                      <xs:element type="xs:string" name="UnitMeasurementCd"/>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                                <xs:element type="xs:byte" name="LeasedVehInd"/>
                                <xs:element type="xs:byte" name="NumCylinders"/>
                                <xs:element type="xs:string" name="VehIdentificationNumber"/>
                                <xs:element type="xs:string" name="VehSymbolCd"/>
                                <xs:element type="xs:byte" name="DaytimeRunningLightInd"/>
                                <xs:element type="xs:string" name="GaragingCd"/>
                                <xs:element name="DistanceOneWay">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element type="xs:byte" name="NumUnits"/>
                                      <xs:element type="xs:string" name="UnitMeasurementCd"/>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                                <xs:element name="OdometerReading">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element type="xs:byte" name="NumUnits"/>
                                      <xs:element type="xs:string" name="UnitMeasurementCd"/>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                                <xs:element type="xs:string" name="VehPerformanceCd"/>
                                <xs:element type="xs:string" name="SalvagedInd"/>
                                <xs:element name="Coverage" maxOccurs="unbounded" minOccurs="0">
                                  <xs:complexType>
                                    <xs:sequence>
                                      <xs:element type="xs:string" name="CoverageCd"/>
                                      <xs:element type="xs:string" name="CoverageDesc"/>
                                      <xs:element name="Limit" maxOccurs="unbounded" minOccurs="0">
                                        <xs:complexType>
                                          <xs:sequence>
                                            <xs:element type="xs:int" name="FormatInteger"/>
                                            <xs:element type="xs:string" name="LimitAppliesToCd" minOccurs="0"/>
                                          </xs:sequence>
                                        </xs:complexType>
                                      </xs:element>
                                      <xs:element type="xs:byte" name="com.asp_VehSymbol" minOccurs="0"/>
                                      <xs:element name="Deductible" minOccurs="0">
                                        <xs:complexType>
                                          <xs:sequence>
                                            <xs:element type="xs:short" name="FormatInteger"/>
                                          </xs:sequence>
                                        </xs:complexType>
                                      </xs:element>
                                    </xs:sequence>
                                  </xs:complexType>
                                </xs:element>
                                <xs:element type="xs:byte" name="com.asp_IsTurbo"/>
                                <xs:element type="xs:string" name="VehUseCd"/>
                                <xs:element type="xs:byte" name="com.asp_vinOverride"/>
                              </xs:sequence>
                              <xs:attribute type="xs:string" name="id"/>
                              <xs:attribute type="xs:string" name="LocationRef"/>
                            </xs:complexType>
                          </xs:element>
                        </xs:sequence>
                      </xs:complexType>
                    </xs:element>
                    <xs:element name="Location" maxOccurs="unbounded" minOccurs="0">
                      <xs:complexType>
                        <xs:sequence>
                          <xs:element name="Addr">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element type="xs:string" name="AddrTypeCd"/>
                                <xs:element type="xs:string" name="Addr1"/>
                                <xs:element type="xs:string" name="City"/>
                                <xs:element type="xs:string" name="StateProvCd"/>
                                <xs:element type="xs:int" name="PostalCode"/>
                                <xs:element type="xs:string" name="County" minOccurs="0"/>
                                <xs:element type="xs:string" name="com.asp_OutsideCityLimits"/>
                                <xs:element type="xs:string" name="com.asp_AreaIdentifier"/>
                                <xs:element type="xs:byte" name="com.asp_OverrideAddress"/>
                              </xs:sequence>
                            </xs:complexType>
                          </xs:element>
                        </xs:sequence>
                        <xs:attribute type="xs:string" name="id" use="optional"/>
                      </xs:complexType>
                    </xs:element>
                    <xs:element type="xs:string" name="com.asp_PersonalInjuryProtection"/>
                    <xs:element type="xs:byte" name="com.asp_MiniTort"/>
                    <xs:element type="xs:byte" name="com.asp_UMBI"/>
                    <xs:element name="com.asp_FeeType">
                      <xs:complexType>
                        <xs:sequence>
                          <xs:element type="xs:string" name="FeeName"/>
                          <xs:element type="xs:string" name="FeeValue"/>
                        </xs:sequence>
                      </xs:complexType>
                    </xs:element>
                    <xs:element type="xs:string" name="com.asp_DocumentDelivery"/>
                  </xs:sequence>
                </xs:complexType>
              </xs:element>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>