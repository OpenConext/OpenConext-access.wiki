# Jira API interfaces
`required: true` means that the key must be provided when creating (POST) an issue of the type, except when `hasDefaultValue: true` in which case the parameter gets the mentioned default value.

# CXT
## CXT issue requirements
```
curl --request GET \
  --url https://sd-jira-staging.surf.nl/jira/rest/api/2/issue/createmeta/CXT/issuetypes/11106 \
  --header 'authorization: Bearer xxx'
```
```
{
  "maxResults": 50,
  "startAt": 0,
  "total": 31,
  "isLast": true,
  "values": [
    {
      "required": true,
      "schema": {
        "type": "string",
        "system": "summary"
      },
      "name": "Summary",
      "fieldId": "summary",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": true,
      "schema": {
        "type": "issuetype",
        "system": "issuetype"
      },
      "name": "Issue Type",
      "fieldId": "issuetype",
      "hasDefaultValue": false,
      "operations": [],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/issuetype/11106",
          "id": "11106",
          "description": "",
          "iconUrl": "https://sd-jira-staging.surf.nl/jira/secure/viewavatar?size=xsmall&avatarId=10308&avatarType=issuetype",
          "name": "SSI Change",
          "subtask": false,
          "avatarId": 10308
        }
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "priority",
        "system": "priority"
      },
      "name": "Priority",
      "fieldId": "priority",
      "hasDefaultValue": true,
      "operations": [
        "set"
      ],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/priority/10802",
          "iconUrl": "https://sd-jira-staging.surf.nl/jira/images/icons/priorities/highest.svg",
          "name": "Highest",
          "id": "10802"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/priority/10100",
          "iconUrl": "https://sd-jira-staging.surf.nl/jira/images/icons/priorities/high.svg",
          "name": "High",
          "id": "10100"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/priority/10101",
          "iconUrl": "https://sd-jira-staging.surf.nl/jira/images/icons/priorities/medium.svg",
          "name": "Medium",
          "id": "10101"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/priority/10102",
          "iconUrl": "https://sd-jira-staging.surf.nl/jira/images/icons/priorities/low.svg",
          "name": "Low",
          "id": "10102"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/priority/10803",
          "iconUrl": "https://sd-jira-staging.surf.nl/jira/images/icons/priorities/lowest.svg",
          "name": "Lowest",
          "id": "10803"
        }
      ],
      "defaultValue": {
        "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/priority/10101",
        "iconUrl": "https://sd-jira-staging.surf.nl/jira/images/icons/priorities/medium.svg",
        "name": "Medium",
        "id": "10101"
      }
    },
    {
      "required": true,
      "schema": {
        "type": "option",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:select",
        "customId": 16092
      },
      "name": "Support level",
      "fieldId": "customfield_16092",
      "hasDefaultValue": true,
      "operations": [
        "set"
      ],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14652",
          "value": "First Line",
          "id": "14652",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14660",
          "value": "Second Line",
          "id": "14660",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14629",
          "value": "Third Line",
          "id": "14629",
          "disabled": false
        }
      ],
      "defaultValue": {
        "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14652",
        "value": "First Line",
        "id": "14652",
        "disabled": false
      }
    },
    {
      "required": true,
      "schema": {
        "type": "user",
        "system": "reporter"
      },
      "name": "Reporter",
      "fieldId": "reporter",
      "autoCompleteUrl": "https://sd-jira-staging.surf.nl/jira/rest/api/latest/user/search?username=",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "system": "description"
      },
      "name": "Description",
      "fieldId": "description",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "array",
        "items": "attachment",
        "system": "attachment"
      },
      "name": "Attachment",
      "fieldId": "attachment",
      "hasDefaultValue": false,
      "operations": []
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textfield",
        "customId": 13018
      },
      "name": "SP EntityID",
      "fieldId": "customfield_13018",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textfield",
        "customId": 13012
      },
      "name": "IdP EntityID",
      "fieldId": "customfield_13012",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textarea",
        "customId": 13005
      },
      "name": "Additional information",
      "fieldId": "customfield_13005",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textfield",
        "customId": 13007
      },
      "name": "Dispatcher",
      "fieldId": "customfield_13007",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textfield",
        "customId": 13009
      },
      "name": "Email From",
      "fieldId": "customfield_13009",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textfield",
        "customId": 13008
      },
      "name": "Email CC",
      "fieldId": "customfield_13008",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textfield",
        "customId": 13010
      },
      "name": "Email To",
      "fieldId": "customfield_13010",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "date",
        "system": "duedate"
      },
      "name": "Due Date",
      "fieldId": "duedate",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textfield",
        "customId": 13809
      },
      "name": "SURFconext Manage ID",
      "fieldId": "customfield_13809",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "option",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:select",
        "customId": 14800
      },
      "name": "Service_type",
      "fieldId": "customfield_14800",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/13800",
          "value": "saml20_sp",
          "id": "13800",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/13801",
          "value": "oidc10_rp",
          "id": "13801",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/13802",
          "value": "single_tenant_template",
          "id": "13802",
          "disabled": false
        }
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textarea",
        "customId": 15300
      },
      "name": "Optional Message",
      "fieldId": "customfield_15300",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "array",
        "items": "user",
        "custom": "com.atlassian.servicedesk:sd-request-participants",
        "customId": 12100
      },
      "name": "Request participants",
      "fieldId": "customfield_12100",
      "hasDefaultValue": false,
      "operations": [
        "add",
        "set",
        "remove"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "array",
        "items": "user",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:multiuserpicker",
        "customId": 15901
      },
      "name": "Approvers",
      "fieldId": "customfield_15901",
      "autoCompleteUrl": "https://sd-jira-staging.surf.nl/jira/rest/api/1.0/users/picker?fieldName=customfield_15901&query=",
      "hasDefaultValue": false,
      "operations": [
        "add",
        "set",
        "remove"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "array",
        "items": "sd-customerorganization",
        "custom": "com.atlassian.servicedesk:sd-customer-organizations",
        "customId": 14400
      },
      "name": "Organizations",
      "fieldId": "customfield_14400",
      "autoCompleteUrl": "https://sd-jira-staging.surf.nl/jira/rest/servicedesk/1/customer/organisations/project/11000/search?query=",
      "hasDefaultValue": false,
      "operations": [
        "add",
        "set",
        "remove"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "option",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:select",
        "customId": 16058
      },
      "name": "Service",
      "fieldId": "customfield_16058",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14623",
          "value": "Cartesius",
          "id": "14623",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15113",
          "value": "CopyrightCheck",
          "id": "15113",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14663",
          "value": "Custom Cloud Solutions",
          "id": "14663",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14661",
          "value": "Data Archive",
          "id": "14661",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14657",
          "value": "Data Repository",
          "id": "14657",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14903",
          "value": "edubadges",
          "id": "14903",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15010",
          "value": "eduID",
          "id": "15010",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15403",
          "value": "eduroam",
          "id": "15403",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14901",
          "value": "edusources",
          "id": "14901",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15109",
          "value": "EduVPN",
          "id": "15109",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14651",
          "value": "Experimental Technologies Platform",
          "id": "14651",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14643",
          "value": "Front End Storage",
          "id": "14643",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14649",
          "value": "General Questions",
          "id": "14649",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14665",
          "value": "GRID",
          "id": "14665",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14902",
          "value": "HBO Kennisbank",
          "id": "14902",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14662",
          "value": "HPC Cloud",
          "id": "14662",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14654",
          "value": "iRODS Hosting",
          "id": "14654",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14670",
          "value": "Jupyter (on Snellius)",
          "id": "14670",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14642",
          "value": "Lisa",
          "id": "14642",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15901",
          "value": "LUMI",
          "id": "15901",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14668",
          "value": "Object Store",
          "id": "14668",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14672",
          "value": "ODISSEI Secure Supercomputer ",
          "id": "14672",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14655",
          "value": "Persistent Identifier / Handle / EPIC",
          "id": "14655",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14640",
          "value": "Public Cloud",
          "id": "14640",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15011",
          "value": "Publinova",
          "id": "15011",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14666",
          "value": "RDM Storage Scale-out",
          "id": "14666",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14667",
          "value": "Research Cloud",
          "id": "14667",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14669",
          "value": "Research Drive",
          "id": "14669",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15300",
          "value": "ShareControl",
          "id": "15300",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14671",
          "value": "Snellius",
          "id": "14671",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14632",
          "value": "Spider",
          "id": "14632",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14800",
          "value": "SURF Research Access Management (SRAM)",
          "id": "14800",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15108",
          "value": "SURFcertificaten",
          "id": "15108",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15111",
          "value": "SURFconext",
          "id": "15111",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15200",
          "value": "SURFcumulus",
          "id": "15200",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14803",
          "value": "SURFdashboard",
          "id": "14803",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15000",
          "value": "SURFdrive",
          "id": "15000",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14645",
          "value": "SURFeduhub",
          "id": "14645",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15112",
          "value": "SURFfilesender",
          "id": "15112",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/15110",
          "value": "SURFmailfilter",
          "id": "15110",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14904",
          "value": "SURFsharekit",
          "id": "14904",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14900",
          "value": "SURFsoc",
          "id": "14900",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14659",
          "value": "Training",
          "id": "14659",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14664",
          "value": "YODA Hosting",
          "id": "14664",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16200",
          "value": "AI at SURF",
          "id": "16200",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14656",
          "value": "I am not sure",
          "id": "14656",
          "disabled": false
        }
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "array",
        "items": "group",
        "custom": "com.atlassian.servicedesk:sd-request-groups",
        "customId": 17000
      },
      "name": "Groups",
      "fieldId": "customfield_17000",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "user",
        "system": "assignee"
      },
      "name": "Assignee",
      "fieldId": "assignee",
      "autoCompleteUrl": "https://sd-jira-staging.surf.nl/jira/rest/api/latest/user/assignable/search?issueKey=null&username=",
      "hasDefaultValue": true,
      "operations": [
        "set"
      ],
      "defaultValue": {
        "name": "-1"
      }
    },
    {
      "required": false,
      "schema": {
        "type": "securitylevel",
        "system": "security"
      },
      "name": "Security Level",
      "fieldId": "security",
      "hasDefaultValue": true,
      "operations": [
        "set"
      ],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/securitylevel/10300",
          "id": "10300",
          "description": "Default",
          "name": "Default"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/securitylevel/10301",
          "id": "10301",
          "description": "Private",
          "name": "Private"
        }
      ],
      "defaultValue": {
        "id": "10300",
        "name": "Default",
        "description": "Default",
        "schemeId": 10200
      }
    },
    {
      "required": false,
      "schema": {
        "type": "array",
        "items": "string",
        "system": "labels"
      },
      "name": "Labels",
      "fieldId": "labels",
      "autoCompleteUrl": "https://sd-jira-staging.surf.nl/jira/rest/api/1.0/labels/suggest?query=",
      "hasDefaultValue": false,
      "operations": [
        "add",
        "set",
        "remove"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "option",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:select",
        "customId": 13020
      },
      "name": "Severity",
      "fieldId": "customfield_13020",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/12505",
          "value": "minor",
          "id": "12505",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/12506",
          "value": "feature",
          "id": "12506",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/12507",
          "value": "major",
          "id": "12507",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/12508",
          "value": "block",
          "id": "12508",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/12509",
          "value": "crash",
          "id": "12509",
          "disabled": false
        }
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:url",
        "customId": 13011
      },
      "name": "External issue URL",
      "fieldId": "customfield_13011",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "array",
        "items": "component",
        "system": "components"
      },
      "name": "Component/s",
      "fieldId": "components",
      "hasDefaultValue": false,
      "operations": [
        "add",
        "set",
        "remove"
      ],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/component/10100",
          "id": "10100",
          "name": "Bellen"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/component/10101",
          "id": "10101",
          "name": "Conext"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/component/10102",
          "id": "10102",
          "name": "Federatie"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/component/10103",
          "id": "10103",
          "name": "Heartbleed"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/component/10104",
          "id": "10104",
          "name": "Heartbleed-test"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/component/10105",
          "id": "10105",
          "name": "Mailing"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/component/10106",
          "id": "10106",
          "name": "Migratie"
        }
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textarea",
        "customId": 13021
      },
      "name": "Steps to reproduce",
      "fieldId": "customfield_13021",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": true,
      "schema": {
        "type": "project",
        "system": "project"
      },
      "name": "Project",
      "fieldId": "project",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/project/11000",
          "id": "11000",
          "key": "CXT",
          "name": "SURFconext-beheer",
          "projectTypeKey": "service_desk",
          "avatarUrls": {
            "48x48": "https://sd-jira-staging.surf.nl/jira/secure/projectavatar?pid=11000&avatarId=10201",
            "24x24": "https://sd-jira-staging.surf.nl/jira/secure/projectavatar?size=small&pid=11000&avatarId=10201",
            "16x16": "https://sd-jira-staging.surf.nl/jira/secure/projectavatar?size=xsmall&pid=11000&avatarId=10201",
            "32x32": "https://sd-jira-staging.surf.nl/jira/secure/projectavatar?size=medium&pid=11000&avatarId=10201"
          },
          "projectCategory": {
            "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/projectCategory/10100",
            "id": "10100",
            "description": "",
            "name": "SupportTeam"
          }
        }
      ]
    }
  ]
}
```

## Create CXT issue
```
curl --request POST \
  --url https://sd-jira-staging.surf.nl/jira/rest/api/2/issue \
  --header 'authorization: Bearer xxx' \
  --header 'content-type: application/json' \
  --data '{
  "fields": {
    "customfield_13009": "admin@example.com",
    "summary": "Connection request requested by Admin Doe for Dummy IdP.",
    "issuetype": {
      "id": "11106"
    },
    "duedate": "2026-06-25",
    "customfield_13012": "http://mock-idp",
    "project": {
      "key": "CXT"
    },
    "description": "Connection request requested by Admin Doe for Dummy IdP.",
    "customfield_14800": {
      "value": "oidc10_rp"
    },
    "customfield_13018": "SURFACCESS-2118399c-9bdd-4784-811c-09f546dd4294"
  }
}'
```
```
{
  "id": "402715",
  "key": "CXT-88813",
  "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/issue/402715"
}
```

# QTC
## QTC issue information
```
curl --request GET \
  --url https://sd-jira-staging.surf.nl/jira/rest/api/2/issue/createmeta/QTC/issuetypes/11300 \
  --header 'authorization: Bearer xxx'
```

```
{
  "maxResults": 50,
  "startAt": 0,
  "total": 21,
  "isLast": true,
  "values": [
    {
      "required": false,
      "schema": {
        "type": "issuetype",
        "system": "issuetype"
      },
      "name": "Issue Type",
      "fieldId": "issuetype",
      "hasDefaultValue": false,
      "operations": [],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/issuetype/11300",
          "id": "11300",
          "description": "Created by Jira Service Desk.",
          "iconUrl": "https://sd-jira-staging.surf.nl/jira/secure/viewavatar?size=xsmall&avatarId=10320&avatarType=issuetype",
          "name": "Service Request",
          "subtask": false,
          "avatarId": 10320
        }
      ]
    },
    {
      "required": true,
      "schema": {
        "type": "string",
        "system": "summary"
      },
      "name": "Summary",
      "fieldId": "summary",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "system": "description"
      },
      "name": "Description",
      "fieldId": "description",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "option",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:select",
        "customId": 16058
      },
      "name": "Service",
      "fieldId": "customfield_16058",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17150",
          "value": "AI at SURF",
          "id": "17150",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17100",
          "value": "Cartesius",
          "id": "17100",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17600",
          "value": "Consulting",
          "id": "17600",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17101",
          "value": "CopyRIGHT",
          "id": "17101",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17102",
          "value": "CopyrightCheck",
          "id": "17102",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17103",
          "value": "Custom Cloud Solutions",
          "id": "17103",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17104",
          "value": "Data Archive",
          "id": "17104",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17105",
          "value": "Data Repository",
          "id": "17105",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17106",
          "value": "edubadges",
          "id": "17106",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17107",
          "value": "eduID",
          "id": "17107",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17108",
          "value": "eduroam",
          "id": "17108",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17109",
          "value": "edusources",
          "id": "17109",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17110",
          "value": "EduVPN",
          "id": "17110",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17111",
          "value": "Experimental Technologies Platform",
          "id": "17111",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17112",
          "value": "Front End Storage",
          "id": "17112",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17113",
          "value": "General Questions",
          "id": "17113",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/18401",
          "value": "geteduroam",
          "id": "18401",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17114",
          "value": "GRID",
          "id": "17114",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17115",
          "value": "HBO Kennisbank",
          "id": "17115",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17116",
          "value": "HPC Cloud",
          "id": "17116",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17151",
          "value": "I am not sure",
          "id": "17151",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17117",
          "value": "iRODS Hosting",
          "id": "17117",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17118",
          "value": "Jupyter (on Snellius)",
          "id": "17118",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17119",
          "value": "Lisa",
          "id": "17119",
          "disabled": true
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17120",
          "value": "LUMI",
          "id": "17120",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17121",
          "value": "NetherLight",
          "id": "17121",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17122",
          "value": "Object Store",
          "id": "17122",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17123",
          "value": "ODISSEI Secure Supercomputer",
          "id": "17123",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17124",
          "value": "Persistent Identifier / Handle / EPIC",
          "id": "17124",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17125",
          "value": "Public Cloud",
          "id": "17125",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17126",
          "value": "Publinova",
          "id": "17126",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17127",
          "value": "RDM Storage Scale-out",
          "id": "17127",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17128",
          "value": "Research Cloud",
          "id": "17128",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17129",
          "value": "Research Drive",
          "id": "17129",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17130",
          "value": "Secondary Site Connection",
          "id": "17130",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17131",
          "value": "ShareControl",
          "id": "17131",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17132",
          "value": "Snellius",
          "id": "17132",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17133",
          "value": "Spider",
          "id": "17133",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17134",
          "value": "SURF Network",
          "id": "17134",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17135",
          "value": "SURF Network International",
          "id": "17135",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17136",
          "value": "SURF Network Internet Reseller",
          "id": "17136",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17137",
          "value": "SURF Research Access Management (SRAM)",
          "id": "17137",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17138",
          "value": "SURFcertificaten",
          "id": "17138",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17139",
          "value": "SURFconext",
          "id": "17139",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17140",
          "value": "SURFcumulus",
          "id": "17140",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17141",
          "value": "SURFdashboard",
          "id": "17141",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17142",
          "value": "SURFdrive",
          "id": "17142",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17143",
          "value": "SURFeduhub",
          "id": "17143",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17144",
          "value": "SURFfilesender",
          "id": "17144",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17145",
          "value": "SURFmailfilter",
          "id": "17145",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17146",
          "value": "SURFsharekit",
          "id": "17146",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17147",
          "value": "SURFsoc",
          "id": "17147",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17148",
          "value": "Training",
          "id": "17148",
          "disabled": false
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17149",
          "value": "YODA Hosting",
          "id": "17149",
          "disabled": false
        }
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "option-with-child",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:cascadingselect",
        "customId": 16011
      },
      "name": "Institute",
      "fieldId": "customfield_16011",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14560",
          "value": "Universities",
          "id": "14560",
          "disabled": false,
          "children": [
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14610",
              "value": "Erasmus Universiteit Rotterdam",
              "id": "14610",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14631",
              "value": "Open Universiteit",
              "id": "14631",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14604",
              "value": "Radboud Universiteit Nijmegen",
              "id": "14604",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14615",
              "value": "Rijksuniversiteit Groningen",
              "id": "14615",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14608",
              "value": "Technische Universiteit Delft",
              "id": "14608",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14589",
              "value": "Technische Universiteit Eindhoven",
              "id": "14589",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14573",
              "value": "Tilburg University",
              "id": "14573",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14588",
              "value": "Universiteit Leiden",
              "id": "14588",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14600",
              "value": "Universiteit Maastricht",
              "id": "14600",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14599",
              "value": "Universiteit Twente",
              "id": "14599",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14616",
              "value": "Universiteit Utrecht",
              "id": "14616",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14648",
              "value": "Universiteit van Amsterdam",
              "id": "14648",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14582",
              "value": "Vrije Universiteit Amsterdam",
              "id": "14582",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14653",
              "value": "Wageningen UR",
              "id": "14653",
              "disabled": false
            }
          ]
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14540",
          "value": "Colleges of applied sciences (HBO)",
          "id": "14540",
          "disabled": false,
          "children": [
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14607",
              "value": "Aeres Hogeschool",
              "id": "14607",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14626",
              "value": "Amsterdamse Hogeschool voor de Kunsten",
              "id": "14626",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14542",
              "value": "ArtEZ hogeschool voor de kunsten",
              "id": "14542",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14621",
              "value": "Avans Hogeschool",
              "id": "14621",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14614",
              "value": "Breda University of Applied Sciences",
              "id": "14614",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14576",
              "value": "Christelijke Hogeschool Ede",
              "id": "14576",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14593",
              "value": "Codarts Rotterdam",
              "id": "14593",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14650",
              "value": "De Haagse Hogeschool",
              "id": "14650",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14638",
              "value": "Design Academy Eindhoven",
              "id": "14638",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14555",
              "value": "Driestar Hogeschool",
              "id": "14555",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14617",
              "value": "Fontys Hogeschool",
              "id": "14617",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14619",
              "value": "Gerrit Rietveld Academie",
              "id": "14619",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14598",
              "value": "HAN University of Applied Sciences",
              "id": "14598",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14633",
              "value": "Hanzehogeschool Groningen",
              "id": "14633",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14637",
              "value": "HAS Hogeschool",
              "id": "14637",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14547",
              "value": "Hogeschool de Kempel",
              "id": "14547",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14612",
              "value": "Hogeschool der Kunsten Den Haag",
              "id": "14612",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14618",
              "value": "Hogeschool Inholland",
              "id": "14618",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14628",
              "value": "Hogeschool iPabo",
              "id": "14628",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14592",
              "value": "Hogeschool KPZ",
              "id": "14592",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14627",
              "value": "Hogeschool Leiden",
              "id": "14627",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14641",
              "value": "Hogeschool Rotterdam",
              "id": "14641",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14611",
              "value": "Hogeschool Utrecht",
              "id": "14611",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14606",
              "value": "Hogeschool van Amsterdam",
              "id": "14606",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14622",
              "value": "Hogeschool van Arnhem en Nijmegen",
              "id": "14622",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14620",
              "value": "Hogeschool Viaa",
              "id": "14620",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14574",
              "value": "Hogeschool voor de Kunsten Utrecht",
              "id": "14574",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14545",
              "value": "Hotelschool The Hague",
              "id": "14545",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14591",
              "value": "HZ University of Applied Sciences",
              "id": "14591",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16143",
              "value": "IHE Delft Institute for Water Education",
              "id": "16143",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14546",
              "value": "Iselinge Hogeschool",
              "id": "14546",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14636",
              "value": "Koninklijke Academie van Beeldende Kunsten",
              "id": "14636",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14639",
              "value": "Marnix Academie",
              "id": "14639",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14634",
              "value": "NHL  Stenden Hogeschool",
              "id": "14634",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16139",
              "value": "Nyenrode Business Universiteit",
              "id": "16139",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16137",
              "value": "Politieacademie",
              "id": "16137",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14561",
              "value": "Saxion",
              "id": "14561",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14564",
              "value": "Stenden",
              "id": "14564",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16140",
              "value": "Stichting Opleidingen Musculoskeletale Therapie",
              "id": "16140",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16141",
              "value": "Theologische Universiteit Utrecht",
              "id": "16141",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14567",
              "value": "Thomas More Hogeschool",
              "id": "14567",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16138",
              "value": "Universiteit voor Humanistiek",
              "id": "16138",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16142",
              "value": "University College Roosevelt",
              "id": "16142",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14556",
              "value": "Van Hall Larenstein University of Applied Sciences",
              "id": "14556",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14635",
              "value": "Windesheim",
              "id": "14635",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14541",
              "value": "Zuyd Hogeschool",
              "id": "14541",
              "disabled": false
            }
          ]
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16154",
          "value": "Middelbaar Beroepsonderwijs (MBO)",
          "id": "16154",
          "disabled": false,
          "children": [
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16156",
              "value": "Albeda College",
              "id": "16156",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16157",
              "value": "Alfa-college",
              "id": "16157",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16158",
              "value": "Christelijke Onderwijs Groep Vallei & Gelderland-Midden",
              "id": "16158",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16159",
              "value": "Cibap vakschool voor vormgeving",
              "id": "16159",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16160",
              "value": "Curio",
              "id": "16160",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16161",
              "value": "Da Vinci College",
              "id": "16161",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16401",
              "value": "DCTerra",
              "id": "16401",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16600",
              "value": "De Rooi Pannen",
              "id": "16600",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16162",
              "value": "Deltion College",
              "id": "16162",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16163",
              "value": "Firda",
              "id": "16163",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16164",
              "value": "Graafschap College",
              "id": "16164",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16165",
              "value": "Grafisch Lyceum Rotterdam",
              "id": "16165",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16166",
              "value": "Grafisch Lyceum Utrecht",
              "id": "16166",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16167",
              "value": "Hout- en Meubileringscollege (HMC)",
              "id": "16167",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16168",
              "value": "Koning Willem 1 College",
              "id": "16168",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16169",
              "value": "Landstede MBO",
              "id": "16169",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16155",
              "value": "Leidse Instrumentmakers School",
              "id": "16155",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16170",
              "value": "Lentiz Onderwijsgroep",
              "id": "16170",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16171",
              "value": "MBO Amersfoort",
              "id": "16171",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16172",
              "value": "MBO Utrecht",
              "id": "16172",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16173",
              "value": "mboRijnland",
              "id": "16173",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16402",
              "value": "Mediacollege Amsterdam",
              "id": "16402",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16174",
              "value": "Nimeto Utrecht",
              "id": "16174",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16175",
              "value": "Noorderpoort",
              "id": "16175",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16176",
              "value": "Rijn IJssel",
              "id": "16176",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16400",
              "value": "ROC Aventus",
              "id": "16400",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16177",
              "value": "ROC Gilde Opleidingen",
              "id": "16177",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16178",
              "value": "ROC Midden Nederland",
              "id": "16178",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16179",
              "value": "ROC Mondriaan",
              "id": "16179",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16180",
              "value": "ROC Nijmegen",
              "id": "16180",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16181",
              "value": "ROC Nova College",
              "id": "16181",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16182",
              "value": "ROC Rivor",
              "id": "16182",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16403",
              "value": "ROC van Amsterdam-Flevoland",
              "id": "16403",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16183",
              "value": "ROC van Twente",
              "id": "16183",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16184",
              "value": "ROC Zadkine",
              "id": "16184",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16404",
              "value": "Scalda",
              "id": "16404",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16185",
              "value": "SintLucas",
              "id": "16185",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16405",
              "value": "SOMA College",
              "id": "16405",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16186",
              "value": "STC Group",
              "id": "16186",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16194",
              "value": "Stichting Aeres Groep",
              "id": "16194",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16187",
              "value": "Stichting ROC Summa College",
              "id": "16187",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16601",
              "value": "Stichting voor Onderwijs op Reformatorische Grondslag",
              "id": "16601",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16188",
              "value": "SVO vakopleiding food",
              "id": "16188",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16406",
              "value": "Talland",
              "id": "16406",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16407",
              "value": "Ter AA",
              "id": "16407",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16189",
              "value": "VISTA College",
              "id": "16189",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16190",
              "value": "Vonk",
              "id": "16190",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16193",
              "value": "Yonder",
              "id": "16193",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16191",
              "value": "Yuverta",
              "id": "16191",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16192",
              "value": "Zone.college",
              "id": "16192",
              "disabled": false
            }
          ]
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14522",
          "value": "UMC's",
          "id": "14522",
          "disabled": false,
          "children": [
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14532",
              "value": " Academisch Medisch Centrum (AMC)",
              "id": "14532",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14531",
              "value": "Academisch Medisch Centrum (AMC)",
              "id": "14531",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14602",
              "value": "Amsterdam Universitair Medisch Centrum (AUMC)",
              "id": "14602",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14553",
              "value": "Erasmus Medisch Centrum Rotterdam (EMC)",
              "id": "14553",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14625",
              "value": "Leids Universitair Medisch Centrum (LUMC)",
              "id": "14625",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14537",
              "value": "Maastricht Universitair Medisch Centrum + (MUMC+)",
              "id": "14537",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14577",
              "value": "Radboud Universitair Medisch Centrum (RUMC)",
              "id": "14577",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14538",
              "value": "Universitair Medisch Centrum Groningen (UMCG)",
              "id": "14538",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14548",
              "value": "Universitair Medisch Centrum Utrecht (UMCU)",
              "id": "14548",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14585",
              "value": "Vrije Universiteit Medisch Centrum (VUMC)",
              "id": "14585",
              "disabled": true
            }
          ]
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16144",
          "value": "STZ's",
          "id": "16144",
          "disabled": false,
          "children": [
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16145",
              "value": "Amphia Ziekenhuis",
              "id": "16145",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16147",
              "value": "Medisch Centrum Leeuwarden B.V.",
              "id": "16147",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16146",
              "value": "Máxima Medisch Centrum",
              "id": "16146",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16148",
              "value": "Rijnstate Ziekenhuis",
              "id": "16148",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16149",
              "value": "St. Antonius Ziekenhuis",
              "id": "16149",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16150",
              "value": "St. Elisabeth TweeSteden Ziekenhuis",
              "id": "16150",
              "disabled": false
            }
          ]
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14502",
          "value": "Research",
          "id": "14502",
          "disabled": false,
          "children": [
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14527",
              "value": "Centraalbureau voor Schimmelcultures (CBS)",
              "id": "14527",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14526",
              "value": "Data Archiving and Networked Services (DANS)",
              "id": "14526",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14595",
              "value": "Fryske Akademy (FA)",
              "id": "14595",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14563",
              "value": "Hubrecht Instituut voor Ontwikkelingsbiologie en Stamcelonderzoek",
              "id": "14563",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14528",
              "value": "Huygens ING",
              "id": "14528",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14583",
              "value": "ICIN Netherlands Heart Institute (ICIN)",
              "id": "14583",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16151",
              "value": "Integraal Kankercentrum Nederland",
              "id": "16151",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14506",
              "value": "Internationaal Instituut voor Sociale Geschiedenis (IISG)",
              "id": "14506",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14525",
              "value": "KNMI",
              "id": "14525",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14601",
              "value": "Koninklijk Instituut voor Taal-, Land- en Volkenkunde (KITLV)",
              "id": "14601",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16501",
              "value": "Koninklijke Nederlandse Akademie van Wetenschappen",
              "id": "16501",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14524",
              "value": "Max Planck Instituut voor Psycholinguïstiek te Nijmegen",
              "id": "14524",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14511",
              "value": "Meertens Instituut",
              "id": "14511",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14543",
              "value": "Naturalis Biodiversity Center",
              "id": "14543",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16152",
              "value": "Nederlands Forensisch Instituut",
              "id": "16152",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14510",
              "value": "Nederlands Herseninstituut",
              "id": "14510",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14551",
              "value": "Nederlands Instituut voor Ecologie (NIOO-KNAW)",
              "id": "14551",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14505",
              "value": "Nederlands Interdisciplinair Demografisch Instituut (NIDI)",
              "id": "14505",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14508",
              "value": "Nederlands Kanker Instituut (NKI)",
              "id": "14508",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14515",
              "value": "Nederlandse Organisatie voor Wetenschappelijk Onderzoek",
              "id": "14515",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14519",
              "value": "Netherlands Institute for Advanced Study in the Humanities and Social Sciences (NIAS)",
              "id": "14519",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14509",
              "value": "NIOD Instituut voor Oorlogs-, Holocaust- en Genocidestudies",
              "id": "14509",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16195",
              "value": "NWO-I",
              "id": "16195",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14557",
              "value": "NWO-Instituut AMOLF - Physics of functional complex Matter",
              "id": "14557",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14530",
              "value": "NWO-Instituut ARCNL - Advanced Research Center for Nanolithography",
              "id": "14530",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14572",
              "value": "NWO-Instituut ASTRON - Netherlands Institute for Radio Astronomy",
              "id": "14572",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14565",
              "value": "NWO-Instituut CWI - Centrum Wiskunde & Informatica",
              "id": "14565",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14529",
              "value": "NWO-Instituut DIFFER - Dutch Institute For Fundamental Energy Research",
              "id": "14529",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14521",
              "value": "NWO-Instituut Nikhef - Nationaal Instituut voor subatomaire fysica",
              "id": "14521",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14558",
              "value": "NWO-Instituut NIOZ - Koninklijk Nederlands Instituut voor Zeeonderzoek",
              "id": "14558",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14575",
              "value": "NWO-Instituut NSCR - Nederlands Studiecentrum Criminaliteit en Rechtshandhaving",
              "id": "14575",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14544",
              "value": "NWO-Instituut SRON -  Netherlands Institute for Space Research",
              "id": "14544",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14594",
              "value": "Onderzoekers van de Dubble-bundellijn bij de ESRF te Grenoble",
              "id": "14594",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/18400",
              "value": "Planbureau voor de Leefomgeving (PBL)",
              "id": "18400",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14559",
              "value": "Rathenau Instituut",
              "id": "14559",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16502",
              "value": "Rijksdienst voor het Cultureel Erfgoed",
              "id": "16502",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14533",
              "value": "RIVM",
              "id": "14533",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14536",
              "value": "Spinoza Centre for Neuroimaging",
              "id": "14536",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14605",
              "value": "Waddenacademie",
              "id": "14605",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16602",
              "value": "Westerdijk Fungal Biodiversity Institute",
              "id": "16602",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16153",
              "value": "ZonMw",
              "id": "16153",
              "disabled": false
            }
          ]
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14500",
          "value": "Non-members",
          "id": "14500",
          "disabled": false,
          "children": [
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17601",
              "value": "Genetic Cluster Computer (GCC)",
              "id": "17601",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17602",
              "value": "\tPlanbureau voor de Leefomgeving (PBL)",
              "id": "17602",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17603",
              "value": "\tRijksmuseum Amsterdam",
              "id": "17603",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17604",
              "value": "\tStichting Carmelcollege",
              "id": "17604",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17605",
              "value": "Stichting Cito Instituut voor Toetsontwikkeling",
              "id": "17605",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17606",
              "value": "Stichting Fioretti Teylingen",
              "id": "17606",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17607",
              "value": "ZB Bibliotheek van Zeeland",
              "id": "17607",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14584",
              "value": "  MARIN Maritime Research Institute Netherlands ",
              "id": "14584",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17608",
              "value": "Biblionet Groningen",
              "id": "17608",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16603",
              "value": "Centraal Bureau voor de Statistiek (CBS)",
              "id": "16603",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16127",
              "value": "Chemelot Campus",
              "id": "16127",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17609",
              "value": "Coöperatieve Vereniging Breedbandnetwerk Onderwijs Amsterdam u.a.",
              "id": "17609",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14516",
              "value": "Deltares",
              "id": "14516",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14504",
              "value": "Dienst Landbouwkundig Onderzoek (WUR/DLO)",
              "id": "14504",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17610",
              "value": "Dienst Uitvoering Onderwijs - DUO",
              "id": "17610",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17611",
              "value": "Forum Groningen",
              "id": "17611",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17612",
              "value": "Fryske Akademy (FA)",
              "id": "17612",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17613",
              "value": "GGD Amsterdam",
              "id": "17613",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17614",
              "value": "GÉANT Vereniging",
              "id": "17614",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16128",
              "value": "Hartwig Medical Foundation",
              "id": "16128",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16129",
              "value": "IBFD - International Bureau of Fiscal Documentation",
              "id": "16129",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14514",
              "value": "IHE Delft Institute for Water Education",
              "id": "14514",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17615",
              "value": "Kennisnet",
              "id": "17615",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14518",
              "value": "KNMI",
              "id": "14518",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16126",
              "value": "Koninklijk Instituut voor de Tropen",
              "id": "16126",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17616",
              "value": "Landstede Groep",
              "id": "17616",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17617",
              "value": "Max Planck Instituut voor Psycholinguïstiek te Nijmegen",
              "id": "17617",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17618",
              "value": "Ministerie van Onderwijs, Cultuur en Wetenschap",
              "id": "17618",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14568",
              "value": "Naturalis Biodiversity Center",
              "id": "14568",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17619",
              "value": "NBD Biblion",
              "id": "17619",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17620",
              "value": "Nederlands Kanker Instituut (NKI)",
              "id": "17620",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16130",
              "value": "Nederlands Normalisatie Instituut",
              "id": "16130",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17621",
              "value": "Netherlands eScience Center",
              "id": "17621",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14554",
              "value": "NLR Koninklijk Nederlands Lucht- en Ruimtevaartcentrum",
              "id": "14554",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16131",
              "value": "Nuclear Research Group",
              "id": "16131",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17622",
              "value": "Nuffic",
              "id": "17622",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17623",
              "value": "NWO-I",
              "id": "17623",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17624",
              "value": "Onderzoekers van de Dubble-bundellijn bij de ESRF te Grenoble",
              "id": "17624",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17625",
              "value": "Openbare Bibliotheek Amsterdam",
              "id": "17625",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17626",
              "value": "Pluryn",
              "id": "17626",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16132",
              "value": "Prinses Máxima Centrum voor kinderoncologie",
              "id": "16132",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17627",
              "value": "Rathenau Instituut",
              "id": "17627",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14552",
              "value": "RIVM",
              "id": "14552",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17628",
              "value": "Spinoza Centre for Neuroimaging",
              "id": "17628",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17629",
              "value": "SSH Utrecht",
              "id": "17629",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16133",
              "value": "Stichting CentERdata",
              "id": "16133",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17630",
              "value": "Stichting Glaslokaal (OSP)",
              "id": "17630",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17631",
              "value": "Stichting Nederlandse Publieke Omroep",
              "id": "17631",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16134",
              "value": "Stichting Nivel",
              "id": "16134",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17632",
              "value": "Stichting Studielink",
              "id": "17632",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16135",
              "value": "Stichting Wetenschappelijk Onderzoek Verkeersveiligheid",
              "id": "16135",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17633",
              "value": "SURF",
              "id": "17633",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17634",
              "value": "SVO PL",
              "id": "17634",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16136",
              "value": "Trimbos Instituut",
              "id": "16136",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17635",
              "value": "Van Gogh Museum",
              "id": "17635",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/17636",
              "value": "Waddenacademie",
              "id": "17636",
              "disabled": false
            }
          ]
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14520",
          "value": "Other",
          "id": "14520",
          "disabled": false,
          "children": [
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16107",
              "value": "Biblionet Groningen",
              "id": "16107",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16116",
              "value": "Coöperatieve Vereniging Breedbandnetwerk Onderwijs Amsterdam u.a.",
              "id": "16116",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16112",
              "value": "Deltares",
              "id": "16112",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16100",
              "value": "Dienst Uitvoering Onderwijs - DUO",
              "id": "16100",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16108",
              "value": "Forum Groningen",
              "id": "16108",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14570",
              "value": "Genetic Cluster Computer (GCC)",
              "id": "14570",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16124",
              "value": "GGD Amsterdam",
              "id": "16124",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16101",
              "value": "GÉANT Vereniging",
              "id": "16101",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16102",
              "value": "Kennisnet",
              "id": "16102",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14587",
              "value": "Koninklijke Bibliotheek",
              "id": "14587",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16117",
              "value": "Landstede Groep",
              "id": "16117",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16103",
              "value": "Ministerie van Onderwijs, Cultuur en Wetenschap",
              "id": "16103",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14562",
              "value": "Nationaal Archief",
              "id": "14562",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16109",
              "value": "NBD Biblion",
              "id": "16109",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14566",
              "value": "Netherlands eScience Center",
              "id": "14566",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16104",
              "value": "Nuffic",
              "id": "16104",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16110",
              "value": "Openbare Bibliotheek Amsterdam",
              "id": "16110",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14597",
              "value": "Planbureau voor de Leefomgeving (PBL)",
              "id": "14597",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16118",
              "value": "Pluryn",
              "id": "16118",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14624",
              "value": "Politieacademie",
              "id": "14624",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14609",
              "value": "Prinses Maxima Centrum Kinderoncologie",
              "id": "14609",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16114",
              "value": "Rijksmuseum Amsterdam",
              "id": "16114",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16500",
              "value": "SIVON",
              "id": "16500",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16125",
              "value": "SSH Utrecht",
              "id": "16125",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16119",
              "value": "Stichting Carmelcollege",
              "id": "16119",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16105",
              "value": "Stichting Cito Instituut voor Toetsontwikkeling",
              "id": "16105",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16120",
              "value": "Stichting Fioretti Teylingen",
              "id": "16120",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16121",
              "value": "Stichting Glaslokaal (OSP)",
              "id": "16121",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16123",
              "value": "Stichting Nederlandse Publieke Omroep",
              "id": "16123",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16106",
              "value": "Stichting Studielink",
              "id": "16106",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14580",
              "value": "SURF",
              "id": "14580",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16122",
              "value": "SVO PL",
              "id": "16122",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16113",
              "value": "TNO",
              "id": "16113",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/14578",
              "value": "Universiteit voor Humanistiek",
              "id": "14578",
              "disabled": false
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16115",
              "value": "Van Gogh Museum",
              "id": "16115",
              "disabled": true
            },
            {
              "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/customFieldOption/16111",
              "value": "ZB Bibliotheek van Zeeland",
              "id": "16111",
              "disabled": true
            }
          ]
        }
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textfield",
        "customId": 11411
      },
      "name": "Reference Number",
      "fieldId": "customfield_11411",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:url",
        "customId": 11416
      },
      "name": "Reference URL",
      "fieldId": "customfield_11416",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textfield",
        "customId": 16091
      },
      "name": "External ID",
      "fieldId": "customfield_16091",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "date",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:datepicker",
        "customId": 13702
      },
      "name": "Planned Start Date",
      "fieldId": "customfield_13702",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "date",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:datepicker",
        "customId": 11612
      },
      "name": "Waiting date",
      "fieldId": "customfield_11612",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "priority",
        "system": "priority"
      },
      "name": "Priority",
      "fieldId": "priority",
      "hasDefaultValue": true,
      "operations": [
        "set"
      ],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/priority/10802",
          "iconUrl": "https://sd-jira-staging.surf.nl/jira/images/icons/priorities/highest.svg",
          "name": "Highest",
          "id": "10802"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/priority/10100",
          "iconUrl": "https://sd-jira-staging.surf.nl/jira/images/icons/priorities/high.svg",
          "name": "High",
          "id": "10100"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/priority/10101",
          "iconUrl": "https://sd-jira-staging.surf.nl/jira/images/icons/priorities/medium.svg",
          "name": "Medium",
          "id": "10101"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/priority/10102",
          "iconUrl": "https://sd-jira-staging.surf.nl/jira/images/icons/priorities/low.svg",
          "name": "Low",
          "id": "10102"
        },
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/priority/10803",
          "iconUrl": "https://sd-jira-staging.surf.nl/jira/images/icons/priorities/lowest.svg",
          "name": "Lowest",
          "id": "10803"
        }
      ],
      "defaultValue": {
        "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/priority/10101",
        "iconUrl": "https://sd-jira-staging.surf.nl/jira/images/icons/priorities/medium.svg",
        "name": "Medium",
        "id": "10101"
      }
    },
    {
      "required": false,
      "schema": {
        "type": "array",
        "items": "attachment",
        "system": "attachment"
      },
      "name": "Attachment",
      "fieldId": "attachment",
      "hasDefaultValue": false,
      "operations": []
    },
    {
      "required": false,
      "schema": {
        "type": "user",
        "system": "reporter"
      },
      "name": "Reporter",
      "fieldId": "reporter",
      "autoCompleteUrl": "https://sd-jira-staging.surf.nl/jira/rest/api/latest/user/search?username=",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "array",
        "items": "user",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:multiuserpicker",
        "customId": 15901
      },
      "name": "Approvers",
      "fieldId": "customfield_15901",
      "autoCompleteUrl": "https://sd-jira-staging.surf.nl/jira/rest/api/1.0/users/picker?fieldName=customfield_15901&query=",
      "hasDefaultValue": false,
      "operations": [
        "add",
        "set",
        "remove"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "array",
        "items": "issuelinks",
        "system": "issuelinks"
      },
      "name": "Linked Issues",
      "fieldId": "issuelinks",
      "autoCompleteUrl": "https://sd-jira-staging.surf.nl/jira/rest/api/2/issue/picker?currentProjectId=&showSubTaskParent=true&showSubTasks=true&currentIssueKey=null&query=",
      "hasDefaultValue": false,
      "operations": [
        "add"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "array",
        "items": "group",
        "custom": "com.atlassian.servicedesk:sd-request-groups",
        "customId": 17000
      },
      "name": "Groups",
      "fieldId": "customfield_17000",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textfield",
        "customId": 10729
      },
      "name": "Contact Name #1",
      "fieldId": "customfield_10729",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "string",
        "custom": "com.atlassian.jira.plugin.system.customfieldtypes:textfield",
        "customId": 10733
      },
      "name": "Contact Email #1",
      "fieldId": "customfield_10733",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "array",
        "items": "user",
        "custom": "com.atlassian.servicedesk:sd-request-participants",
        "customId": 12100
      },
      "name": "Request participants",
      "fieldId": "customfield_12100",
      "hasDefaultValue": false,
      "operations": [
        "add",
        "set",
        "remove"
      ]
    },
    {
      "required": false,
      "schema": {
        "type": "user",
        "system": "assignee"
      },
      "name": "Assignee",
      "fieldId": "assignee",
      "autoCompleteUrl": "https://sd-jira-staging.surf.nl/jira/rest/api/latest/user/assignable/search?issueKey=null&username=",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ]
    },
    {
      "required": true,
      "schema": {
        "type": "project",
        "system": "project"
      },
      "name": "Project",
      "fieldId": "project",
      "hasDefaultValue": false,
      "operations": [
        "set"
      ],
      "allowedValues": [
        {
          "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/project/11800",
          "id": "11800",
          "key": "QTC",
          "name": "Quote To Cash",
          "projectTypeKey": "service_desk",
          "avatarUrls": {
            "48x48": "https://sd-jira-staging.surf.nl/jira/secure/projectavatar?avatarId=11303",
            "24x24": "https://sd-jira-staging.surf.nl/jira/secure/projectavatar?size=small&avatarId=11303",
            "16x16": "https://sd-jira-staging.surf.nl/jira/secure/projectavatar?size=xsmall&avatarId=11303",
            "32x32": "https://sd-jira-staging.surf.nl/jira/secure/projectavatar?size=medium&avatarId=11303"
          }
        }
      ]
    }
  ]
}
```

## Minimal Create QTC Issue
```
curl --request POST \
  --url https://sd-jira-staging.surf.nl/jira/rest/api/2/issue \
  --header 'authorization: Bearer xxx' \
  --header 'content-type: application/json' \
  --data '{
  "fields": {
    "summary": "Example Quote To Cash request",
    "issuetype": {
      "id": "11300"
    },
    "project": {
      "key": "QTC"
    },
    "description": "Example Quote To Cash request"
  }
}'
```
```
{
  "id": "402714",
  "key": "QTC-1027",
  "self": "https://sd-jira-staging.surf.nl/jira/rest/api/2/issue/402714"
}
```