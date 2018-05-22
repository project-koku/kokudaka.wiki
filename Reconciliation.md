As a user, I want to be able to compare the costs provided by third party providers and the costs calculated using the rate tables themselves.

The comparison should take into account all elements of the rate, including discounts if they are known. 

It should be possible to define a tolerance, under which results are considered equal (i.e. the number provided by AWS is between +- 1% if the calculated one)

For instance, a user is running a single VM in AWS. AWS provides a list of charges associated to the account (EC2, Storage, networking costs). The engine calculates a cost using the metrics provided by AWS and returns it. The user can compare the cost calculated by AWS and the one calculated by Kokudaka.

Reconciliation where the metrics values are different is not part of this use case.