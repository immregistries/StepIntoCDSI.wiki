ContraindicationGuidance is listed in the supporting data but is no referenced in the specification

In the XSD for antigen series, there are two references to `vaccineGroup` and `vaccine`. It appears that `vaccineGroup` maps to `Vaccine Contraindication` and `vaccine` maps to `Antigen Contraindication`. Is this correct? Why the difference in naming? 

Business Rule CALCDTLIVE-4 is referenced twice. Once in 7.5 to calculate Latest Conflict End Interval Date, and once at the end saying it is removed. Which is it? is it removed or used?

FORECASTDTCAN-1 has value 'Latest of all dates administered of any inadvertent administration being evaluated against a target
dose that is part of a patient series that is the basis of the patient series forecast' which combined with 'Date administered of the most recent vaccine dose administered being evaluated against a target dose that is part of a patient series that is the basis of the patient series forecast' removes the need to check for inadvertent administration at all.

written logic such as in DateRule 'CALCDTINT-4' and  many others have unclear sources. 'A patient's minimum interval date must be calculated as the patient's reference dose date plus the minimum
interval.' Plus the minimum interval of what?