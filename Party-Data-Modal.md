# Party:

Party is an Entity that will be a person, vendor, or group company. For Ex In a company, the employee is a party, and the company's client is also a party.

# Example Data:
```
{
	"firstName":"Shashank",
	"lastName":"Kulkarni",
	"mobileNo":"7697370417",
	"gender":"Male",
	"email":"shashank.kulkarni@hotwaxsystems.com",
	"friendsData":[
		{
			"firstName":"Utkarsh",
			"lastName":"Khedekar",
			"city":"Khandwa",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"450001"
		},
		{
			"firstName":"Abhishek",
			"lastName":"Verma",
			"city":"Indore",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"452010"
		},
		{
			"firstName":"Manish",
			"lastName":"Dhote",
			"city":"Indore",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"452010"
		},
		{
			"firstName":"Palsh",
			"lastName":"Bajaj",
			"city":"Indore",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"452010"
		}
	]
}
```
# Insert Queries:
```
SQL for party with person type: INSERT INTO PARTY (PARTY_ID, PARTY_TYPE_ID, STATUS_ID) VALUES ("1000", "PERSON", "PARTY_ENABLED")
```
```
SQL to create value in table person: INSERT INTO PERSON (PARTY_ID, FIRST_NAME, LAST_NAME, GENDER) VALUES ("1000", "SHASHANK", "KULKARNI", "M")
```

