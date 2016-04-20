Welcome to the DocumentLibrary wiki!

Introduction
1.1	Purpose
This document provides specifications to the CountryList API interface(s) of the IOP system.
1.2	Audience
This document is intended for internal and external developers who are using the interface.  The audience is expected to be technical.  Although the interface is system and software agnostic, only basic XML, Web Service and HTTP Post knowledge is assumed.
1.3	References
Document Name	Location
APICommonElements.doc	\\BNBR_System\Design
	
1.4	Definitions, Acronyms, and Abbreviations
Term	Description
IOP	Instant Online Postage. The application that extends CSO® as a web service to eCommerce Enterprises
Dispense	The act of purchasing postage
Partner	A term used throughout this document that refers to any enterprise that wishes to use the IOP system
Carrier pickup	Carrier pickup is a feature that is offered by various carriers, where the package for delivery is picked up from the sender’s location by the carrier
1.5	IOP Usage Requirements


IMPORTANT:

The IOP system requires Partners to always use the Retry Web API call when attempting the same dispense request for the second or subsequent time. Under no circumstances should the Partner send the same Dispense Request more than once to retry a dispense. Should the partner send the same dispense request more than once,
 IOP does not guarantee validation of duplicate Transaction ID in all cases.


2.	API Interface
2.1	API: CountryList
2.1.1	Purpose	
The CountryList API returns a list of Countries supported by the Carrier. 
2.1.2	Soap Message Schema

IMPORTANT:

IOP namespaces (e.g. http://iop.pb.com/WebServices/) below will change between versions of API specs).
Partners are recommended not to hardcode this value.

2.1.2.1	Request
The following is the template of CountryList request.  The placeholders shown need to be replaced with actual values.
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Header>
    <Authentication xmlns="http://iop.pb.com/WebServices/">
  <Signature>ri3gB2CR9l+BKW8XR6Gnx+p503aNwYIGKukeo9fXxltL5Dcpa/39pcWI1cCxbQ8CgpE5NVX983K4Se5F3Z/y2ADINKJ5HmaBAUu4ACvnGPjk2ePB4+NJCAMYCon2840aARH+0xUK43oGvThyB0Tx5w6MEJb5+TtUH4VA3zudrko=</Signature>
      <PartnerID>128634237</PartnerID>
      <SiteID>0</SiteID>
    </Authentication>
  </soap:Header>
  <soap:Body>
    <CountryList xmlns="http://iop.pb.com/WebServices/">
    	<CountryListRequest>
      <Partner ID='123' AccountID='' UserID='Abc' UserName='xyz' TransactionID="" TransactionDateTime=""></Partner>
      <Carrier>string</Carrier>
     </CountryListRequest>
    </CountryList>    
  </soap:Body>
</soap:Envelope>
2.1.2.2	Response
The following is the template of CountryList response.  The placeholders shown will be replaced with actual values.
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <CountryListResponse >     
      <CountryListResult ResponseID="" ResponseDateTime='1234' Site='5555'>   
	<CommonResponse>
    		    <Partner ID='123' UserID='Abc' UserName='xyz' TransactionID="" ></Partner>
    		    <Carrier>string</Carrier>  
		    <ProcessStatus>Completed</ProcessStatus>          
	            <Error Code = '' Description = '' />
        </CommonResponse>
    	  <CountryList>
  	    <Country Code="" Name="" PostalCodeFormat="" />
  	  </CountryList>
</CountryListResult>      
</CountryListResponse>	  
  </soap:Body>
</soap:Envelope>
 
2.1.3	Parameter Definitions
2.1.3.1	SOAP Header Parameters
Element Name	Required / Cardinality	Data Type	Length	Description
Authentication	Cardinality: One	Container		Please refer the APICommonElements document for the details on this element.
	 			

2.1.3.2	SOAP Body Parameters
Element Name	Required / Cardinality	Data type	Length	Description
[element]
Body	Cardinality: One	Container		
[element]
Body/CountryList	Cardinality: One	Container		
[element]
Body/CountryList/CountryListRequest	Cardinality: One	Container		
[element]
Body/CountryList/ CountryListRequest/Partner	Cardinality: One	Container		Please refer the APICommonElements document for the details on this element. 
[element]
Body/CountryList / CountryListRequest/Carrier		Enum		Please refer the APICommonElements document for the details on this element. 
2.1.3.3	SOAP Return Parameters
Element Name	Required / Cardinality	Data type	Length	Description
[element]
Body	Cardinality: One	Container		
[element]
Body/ CountryListResponse	Cardinality: One	Container		
[element]
Body/CountryListResponse/CountryListResult	Cardinality: One	Container		
[attribute]
CountryListResult/ResponseID				Please refer the APICommonElements document for the details on this element. 
[attribute]
CountryListResult/ResponseDateTime				Please refer the APICommonElements document for the details on this element. 
[attribute]
CountryListResult/Site				Please refer the APICommonElements document for the details on this element. 
[element]
Body/CountryListResponse/CommonResponse	Cardinality: One	Container		
[element]
CommonResponse/Partner	Cardinality: One	Container		Please refer the APICommonElements document for the details on this element. 
[element]
CommonResponse/Carrier		Enum		Please refer the APICommonElements document for the details on this element. 
CommonResponse/ProcessStatus	Cardinality: One
Required for Both PrePay and PostPay partners			
Value is this container is always Completed.
Please refer the APICommonElements document for the details on this element.
[element]
CommonResponse/Error				Please refer the APICommonElements document for the details on this element. 
[element]
Body/CountryListResponse/CountryList	Cardinality: One	Container		
[element]
CountryList/Country	Cardinality: 
One to Many	Container		
[attribute]
Country/Code	Yes	String	2..3	ISO Country Code. (In certain cases where ISO country code is not available, unique code will be provided)
[attribute]
Country/Name	Yes	String	1..100	ISO Country Name
[attribute]
Country/PostalCodeFormat	No	String	1..10	Format of the Postal code for a specific country



