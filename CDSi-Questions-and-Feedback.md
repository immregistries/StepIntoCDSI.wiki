ContraindicationGuidance is listed in the supporting data but is not referenced in the specification

Business Rule CALCDTLIVE-4 is referenced twice. Once in 7.5 to calculate Latest Conflict End Interval Date, and once at the end saying it is removed. Which is it? is it removed or used?

FORECASTDTCAN-1 has value 'Latest of all dates administered of any inadvertent administration being evaluated against a target
dose that is part of a patient series that is the basis of the patient series forecast' which combined with 'Date administered of the most recent vaccine dose administered being evaluated against a target dose that is part of a patient series that is the basis of the patient series forecast' removes the need to check for inadvertent administration at all.

written logic such as in DateRule 'CALCDTINT-4' and  many others have unclear sources. 'A patient's minimum interval date must be calculated as the patient's reference dose date plus the minimum
interval.' Plus the minimum interval of what?

in a similar issue, business rule CALCDTINT-1, used for calculating the patient reference dose date (PRDD), sets the PRDD to the most recent previous vaccine dose administered, and in the conditions it references 'The vaccine dose administered'. Is 'The vaccine dose administered' referencing the previous VDA that the PRDD will be set to, or is is referencing the current VDA the dataModel is looking at? unclear.

CONDSKIP-1 has this statement: The vaccine type of the vaccine dose administered is one of the conditional skip vaccine types. But in the supporting data this field is often not valued. I think this should say: The vaccine type of the vaccine dose administered is one of the conditional skip vaccine types, if valued. 
