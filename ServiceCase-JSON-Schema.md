JSON Schema:

```json
{
    "definitions": {
        "individual": {
            "oneOf": [{
                "type": "object",
                "required": ["iri"],
                "properties": {
                    "iri": {
                        "type": "string"
                    },
                    "type": {
                        "type": "string"
                    },
                    "label" : { "type":"string"}
                }
            }, {
                "type": "string"
            }]
        },
        "address": {
            "properties": {
                "Zip_Code": {
                    "type": "string",
                    "minLength": 5,
                    "maxLength": 5
                },
                "Street_Address_State": {
                    "$ref": "#/definitions/individual"
                },
                "fullAddress": {
                    "type": "string"
                },
                "Street_Address_City": {
                    "$ref": "#/definitions/individual"
                },
                "Street_Name": {
                    "type": "string"
                },
                "Street_Number": {
                    "type": "string"
                },
                "hasStreetType": {
                    "$ref": "#/definitions/individual"
                }
            }
        },
        "actor": { "allOf" :[ {"$ref":"#/definitions/individual"},
        {
          "properties":{
            "isModifiedBy": {"type":"string"},
            "isCreatedBy": {"type":"string"},
            "hasUpdatedDate": {"type":"string"},
            "hasServiceActor":{"$ref":"#/definitions/individual"},
            "atAddress":{"$ref":"#/definitions/address"},
            "CellPhoneNumber": { "type":"string"},
            "hasDateCreated": { "type":"string"}
          },
          "additionalProperties":{"$ref":"#/definitions/individual"},
          "required":["hasServiceActor"]
        }]},
        "answer": { "allOf" :[ 
        {
          "properties":{
            "hasServiceField": {"$ref":"#/definitions/individual"},
            "hasAnswerValue": {
               "type":"object", 
               "properties": { "type":{"type":"string"}, "literal":{"type":"string"}},
               "additionalProperties":false
            },
            "hasAnswerObject": {"$ref":"#/definitions/individual"}
           },
          "additionalProperties":{"$ref":"#/definitions/individual"},
          "required":["hasServiceField"]
        }, 
        {"oneOf": [
              { "required":["hasAnswerValue"]},
              { "required":["hasAnswerObject"]}
         ]} ]}        
    },

    "allOf": [{
        "$ref": "#/definitions/individual"
    }, {
        "properties": {
            "boid": {
                "type": "string"
            },
            "properties": {
                "properties": {
                    "hasServiceCaseActor": {
                       "type":"array",
                       "items": { "$ref" : "#/definitions/actor" }
                    },
                    "atAddess": {
                        "$ref": "#/definitions/address"
                    },
                    "hasDateCreated": {
                        "type": "string"
                    },
                    "hasStatus": {
                        "$ref": "#/definitions/individual"
                    },
                   "hasGisDataId": {"type":"string"},
                   "isCreatedBy": {"type":"string"},
                   "hasServiceAnswer":{"type":"array", "items":{"$ref":"#/definitions/answer"}}

                }
            }
        }
    }]
}
```

Here is complete service case sample JSON:
```json
{
    "bo": {
        "boid": "35021468",
        "properties": {
            "hasServiceCaseActor": [{
                "isModifiedBy": "e105551",
                "isCreatedBy": "e105551",
                "hasUpdatedDate": "2014-08-02T20:53:51.000-0400",
                "hasServiceActor": {
                    "participantEntityTable": "COMPANIES",
                    "label": "Other County Department",
                    "iri": "http://www.miamidade.gov/cirm/legacy#CITYCNTY"
                },
                "label": "ServiceCaseActor35021469",
                "atAddress": {
                    "Street_Address_State": {
                        "label": "Florida",
                        "iri": "http://www.miamidade.gov/ontology#Florida"
                    },
                    "label": "Street_Address35021470",
                    "type": "Street_Address",
                    "iri": "http://www.miamidade.gov/ontology#Street_Address35021470"
                },
                "type": "ServiceCaseActor",
                "hasDateCreated": "2014-08-02T20:51:49.000-0400",
                "iri": "http://www.miamidade.gov/ontology#ServiceCaseActor35021469"
            }, {
                "isModifiedBy": "e105551",
                "isCreatedBy": "e105551",
                "hasUpdatedDate": "2014-08-02T20:53:51.000-0400",
                "CellPhoneNumber": "0000000000",
                "hasServiceActor": {
                    "participantEntityTable": "PERSONS",
                    "label": "Citizen",
                    "iri": "http://www.miamidade.gov/cirm/legacy#CITIZEN"
                },
                "label": "ServiceCaseActor35021471",
                "atAddress": {
                    "Street_Address_State": "http://www.miamidade.gov/ontology#Florida",
                    "label": "Street_Address35021472",
                    "type": "Street_Address",
                    "iri": "http://www.miamidade.gov/ontology#Street_Address35021472"
                },
                "type": "ServiceCaseActor",
                "hasDateCreated": "2014-08-02T20:51:49.000-0400",
                "iri": "http://www.miamidade.gov/ontology#ServiceCaseActor35021471"
            }],
            "hasGisDataId": "35021475",
            "isCreatedBy": "e105551",
            "hasServiceAnswer": [{
                "hasAnswerValue": {
                    "type": "http://www.w3.org/2001/XMLSchema#string",
                    "literal": "at bahama breeze"
                },
                "hasServiceField": {
                    "label": "Where on your property is the stray dog confined? (Required)",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_ASSTPUQ3"
                },
                "label": "temp0"
            }, {
                "hasAnswerObject": {
                    "label": "No",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_ASSTROW_YESNO1_NO"
                },
                "hasServiceField": {
                    "label": "Do you own this dog?",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_ASSTROW"
                },
                "label": "temp1"
            }, {
                "hasAnswerObject": {
                    "label": "No",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_DOGTRP_YESNO1_NO"
                },
                "hasServiceField": {
                    "label": "Is the dog in a trap?",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_DOGTRP"
                },
                "label": "temp2"
            }, {
                "hasAnswerObject": {
                    "label": "No",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_ASCKTIME_YESNO1_NO"
                },
                "hasServiceField": {
                    "label": "[Call taker:  Is it a weekday between 7:00 am and 4:00 pm?]",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_ASCKTIME"
                },
                "label": "temp3"
            }, {
                "hasAnswerObject": {
                    "label": "Yes",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_ASSTPUQ2_YESNO1_YES"
                },
                "hasServiceField": {
                    "label": "Will you be on site to sign the animal over? (Required)",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_ASSTPUQ2"
                },
                "label": "temp4"
            }, {
                "hasAnswerObject": {
                    "label": "No",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_ASSTPUQ1_YESNO1_NO"
                },
                "hasServiceField": {
                    "label": "Are you willing to provide your name and  telephone contact information? (Required)",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_ASSTPUQ1"
                },
                "label": "temp5"
            }],
            "hasDueDate": "2014-08-04T20:52:00.000-0400",
            "hasDateLastModified": "2014-08-02T20:55:02.731-0400",
            "hasIntakeMethod": {
                "label": "Phone",
                "iri": "http://www.miamidade.gov/cirm/legacy#PHONE"
            },
            "label": "bo",
            "transient$protected": true,
            "isModifiedBy": "e105551",
            "hasYCoordinate": "492256.686",
            "hasXCoordinate": "855906.691",
            "hasPriority": {
                "label": "3-Standard",
                "iri": "http://www.miamidade.gov/cirm/legacy#STANDARD"
            },
            "hasCaseNumber": "14-10447079",
            "hasDetails": "called in by off duty cutler ridge pd officer....dog locked in car behind bahama breeze restaurant. cancelled by complaintant",
            "hasServiceActivity": [{
                "isModifiedBy": "e105551",
                "hasCompletedTimestamp": "2014-08-02T20:54:46.719-0400",
                "hasUpdatedDate": "2014-08-02T20:54:46.719-0400",
                "hasDueDate": "2014-08-03T20:53:59.739-0400",
                "isAssignedTo": "e105551",
                "label": "ServiceActivity35021474",
                "type": "ServiceActivity",
                "hasDateCreated": "2014-08-02T20:53:48.000-0400",
                "hasOutcome": {
                    "label": "Accepted",
                    "iri": "http://www.miamidade.gov/cirm/legacy#OUTCOME_ACCEPTED"
                },
                "iri": "http://www.miamidade.gov/ontology#ServiceActivity35021474",
                "isAccepted": "true",
                "hasActivity": {
                    "label": "Accept Stray Dog Pick Up",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_ASSDPUA"
                }
            }, {
                "isModifiedBy": "e105551",
                "isCreatedBy": "auto",
                "hasUpdatedDate": "2014-08-02T20:54:46.719-0400",
                "isAssignedTo": "e105551",
                "label": "ServiceActivity35021483",
                "type": "ServiceActivity",
                "hasDateCreated": "2014-08-02T20:54:46.719-0400",
                "iri": "http://www.miamidade.gov/ontology#ServiceActivity35021483",
                "isAccepted": "false",
                "hasActivity": {
                    "label": "CLOSE Assignment?",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_ASININVS"
                }
            }, {
                "isModifiedBy": "e105551",
                "isCreatedBy": "auto",
                "hasUpdatedDate": "2014-08-02T20:54:46.719-0400",
                "hasDueDate": "2014-08-03T20:54:56.289-0400",
                "isAssignedTo": "e105551",
                "label": "ServiceActivity35021484",
                "type": "ServiceActivity",
                "hasDateCreated": "2014-08-02T20:54:46.719-0400",
                "iri": "http://www.miamidade.gov/ontology#ServiceActivity35021484",
                "isAccepted": "false",
                "hasActivity": {
                    "label": "Investigation Result:",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_INVSTRES"
                }
            }, {
                "hasCompletedTimestamp": "2014-08-02T20:55:02.731-0400",
                "isCreatedBy": "auto",
                "hasDueDate": "2014-08-03T20:54:56.289-0400",
                "label": "ServiceActivity35021485",
                "type": "ServiceActivity",
                "iri": "http://www.miamidade.gov/ontology#ServiceActivity35021485",
                "hasOutcome": {
                    "label": "Cancelled by Complainant - Close SR",
                    "iri": "http://www.miamidade.gov/cirm/legacy#OUTCOME_ASCANCL2"
                },
                "isModifiedBy": "e105551",
                "isAssignedTo": "e105551",
                "hasUpdatedDate": "2014-08-02T20:55:02.731-0400",
                "hasDateCreated": "2014-08-02T20:54:46.719-0400",
                "hasActivity": {
                    "label": "Animal Disposition:",
                    "iri": "http://www.miamidade.gov/cirm/legacy#ASSTPU_ASANDISP"
                },
                "isAccepted": "false"
            }, {
                "hasCompletedTimestamp": "2014-08-02T20:55:02.731-0400",
                "isCreatedBy": "e105551",
                "hasUpdatedDate": "2014-08-02T20:55:02.731-0400",
                "label": "ServiceActivity35021794",
                "type": "ServiceActivity",
                "hasDateCreated": "2014-08-02T20:55:02.731-0400",
                "hasOutcome": {
                    "description5": "CLOSED",
                    "label": "Closed",
                    "iri": "http://www.miamidade.gov/cirm/legacy#C-CLOSED"
                },
                "iri": "http://www.miamidade.gov/ontology#ServiceActivity35021794",
                "hasActivity": {
                    "label": "StatusChangeActivity",
                    "iri": "http://www.miamidade.gov/cirm/legacy#StatusChangeActivity"
                }
            }],
            "atAddress": {
                "Zip_Code": "33186",
                "Street_Address_State": "http://www.miamidade.gov/ontology#Florida",
                "fullAddress": "12395 SW 88TH ST",
                "Street_Address_City": {
                    "label": "Miami_Dade_County",
                    "iri": "http://www.miamidade.gov/ontology#Miami_Dade_County"
                },
                "Street_Direction": {
                    "label": "SW",
                    "iri": "http://www.miamidade.gov/ontology#South_West"
                },
                "Street_Name": "88TH",
                "Street_Number": "12395",
                "hasStreetType": {
                    "label": "Street_Type_Street",
                    "iri": "http://www.miamidade.gov/ontology#Street_Type_Street"
                },
                "label": "Street_Address35021473",
                "type": "Street_Address",
                "iri": "http://www.miamidade.gov/ontology#Street_Address35021473"
            },
            "hasDateCreated": "2014-08-02T20:53:48.000-0400",
            "hasStatus": "http://www.miamidade.gov/cirm/legacy#C-CLOSED"
        },
        "type": "ASSTPU",
        "iri": "http://www.miamidade.gov/bo/ASSTPU/35021468#bo"
    },
    "server": "59",
    "ok": true
}
```