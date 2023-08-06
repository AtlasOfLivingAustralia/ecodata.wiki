The illustration below is a logical view of the subset of the ecodata schema that is used by the MERIT application.
Entities exclusive to BioCollect are not illustrated here.

![MERIT Schema](http://www.plantuml.com/plantuml/png/5Sqnie9G30NG_gz25o3fhQ1tnZN4zm9a3859RcJx-gjJdZ71WThixwhUhBfKs6K5ZhmJ1P_3ebZhLIdHTeSuXhPlTEfRQO9nFkU7VjINgHB1fapIzivWcjKaQPDGtCIXKCdX-Bz6yVxp2m00)


| Entity           | Description                                                                                                                                                                                                                |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Project          | A Project is the primary entity in ecodata.  A project in MERIT will contain a series                                                                                                                                      |
| Site             | Sites are usually related to a single project but can be associated with multiple.  Activities take place at a site                                                                                                        |
| Activity         | An activity represents work/events undertaken at a site during a period of time                                                                                                                                            | 
| Output           | Outputs record data about activities                                                                                                                                                                                       |
| Report           | A Report relates to a set of activities that were performed by a Project (usually) during a period of time.  Reports have a simple lifecycle where they can transition from new -> not submitted -> submitted -> approved. |
| Organisation     | Organisations relate to a collection of project.  The relationship can be as a grantee, service provider or sponsor.                                                                                                       |
| Program          | A Program is a collection of projects and sub-programs.                                                                                                                                                                    |
| Document         | Documents are a mechanism to allow files to be attached to ecodata entities.  They can be informational, photo's or logos.                                                                                                 |
| UserPermission   | The UserPermission entity is the mechanism ecodata uses to implement an access control list (ACL) for other entities.  Most permissions relate to Projects but Program and Organisations also have separate permissions    |
| Record           | Records are optionally generated from Activity and Output data.  They are the mechanism via which ALA occurance data is produced for import into the ALA BioCache.                                                         |
| AuditMessage     | All changes to data in ecodata will result an an AuditMessage being created and stored.                                                                                                                                    |
| ActivityForm     | An ActivityForm describes the structure and metadata for a form which will be used to collect data for an Activity and it's associated Output/s                                                                            |
| FormSection      | Describes an independent section of a form                                                                                                                                                                                 |

*Management Units and Programs*
![Management units and programs](http://www.plantuml.com/plantuml/png/5Ssn4S8m30NGdYbWWQYdIdeuAWOGjkBeiEMSz4tM1wfNlZd0Zj7gwQAMwiWol9utO8yhaVCn5SKsNYF4KpU8OKgzqQ5lfGMLux7UzADMbX5mhieagMS6qwfLWdRlnRd5OldEnaMQ69wcY6d_lxDO_la5)