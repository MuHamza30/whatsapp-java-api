
# Contact 25

## Structure

`Contact25`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Addresses` | [`List<Address>`](../../doc/models/address.md) | Required | - | List<Address> getAddresses() | setAddresses(List<Address> addresses) |
| `Birthday` | `String` | Required | - | String getBirthday() | setBirthday(String birthday) |
| `Emails` | [`List<Email>`](../../doc/models/email.md) | Required | - | List<Email> getEmails() | setEmails(List<Email> emails) |
| `Name` | [`Name`](../../doc/models/name.md) | Required | - | Name getName() | setName(Name name) |
| `Org` | [`Org`](../../doc/models/org.md) | Required | - | Org getOrg() | setOrg(Org org) |
| `Phones` | [`List<Phone>`](../../doc/models/phone.md) | Required | - | List<Phone> getPhones() | setPhones(List<Phone> phones) |
| `Urls` | [`List<Url>`](../../doc/models/url.md) | Required | - | List<Url> getUrls() | setUrls(List<Url> urls) |

## Example (as JSON)

```json
{
  "addresses": [
    {
      "street": "<ADDRESS_STREET>",
      "city": "<ADDRESS_CITY>",
      "state": "<ADDRESS_STATE>",
      "zip": "<ADDRESS_ZIP>",
      "country": "<ADDRESS_COUNTRY>",
      "country_code": "<ADDRESS_COUNTRY_CODE>",
      "type": "<HOME|WORK>"
    }
  ],
  "birthday": "<CONTACT_BIRTHDAY>",
  "emails": [
    {
      "email": "<CONTACT_EMAIL>",
      "type": "<WORK|HOME>"
    }
  ],
  "name": {
    "formatted_name": "<CONTACT_FORMATTED_NAME>",
    "first_name": "<CONTACT_FIRST_NAME>",
    "last_name": "<CONTACT_LAST_NAME>",
    "middle_name": "<CONTACT_MIDDLE_NAME>",
    "suffix": "<CONTACT_SUFFIX>",
    "prefix": "<CONTACT_PREFIX>"
  },
  "org": {
    "company": "<CONTACT_ORG_COMPANY>",
    "department": "<CONTACT_ORG_DEPARTMENT>",
    "title": "<CONTACT_ORG_TITLE>"
  },
  "phones": [
    {
      "phone": "<CONTACT_PHONE>",
      "wa_id": "<CONTACT_WA_ID>",
      "type": "<HOME|WORK>"
    }
  ],
  "urls": [
    {
      "url": "<CONTACT_URL>",
      "type": "<HOME|WORK>"
    }
  ]
}
```

