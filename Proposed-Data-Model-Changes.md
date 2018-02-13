# 1. Patient and Sample Relationship
* Current - sample_id in patient table
* Proposed - patient_id in sample table
</br>
**Reasons**
1. Current says that patient cannot exist without a sample
1. Current says that we need to create a copy of a person for each sample
1. Proposed will allow a person to have multiple samples with no duplicate data
1. Many to many relationship should never exist so no need for duplicate table