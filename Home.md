Welcome to the SemanticEHR wiki!

EHR stands for **Electronic Health Record**. The application is used for storing and sharing medical data:

* data from various medical checkups and examinations 
* physiological data collected by mobile applications - e.g. heartbeat, physical activity during the day, quality of sleep and other

There is an open standard in medical informatics called **[OpenEHR](http://www.openehr.org/)**, which is used to describe storing of medical data and work with them.

Data structures are represented by **archetypes**, defined by special markup language ADL (_archetype definition language_.) There is a global archetype repository - http://www.openehr.org/ckm/. When someone wants to add a new type of examination (new _archetype_), this archetype must be first approved by OpenEHR community.

The picture below shows intended use cases of prototype SemanticEHR system.

![Prototype Use Case Diagram](https://github.com/ghessova/SemanticEHR/blob/master/wiki/img/SAR_use_case_diagram.png)