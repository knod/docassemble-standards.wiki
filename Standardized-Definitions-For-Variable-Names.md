The point of this list is to allow you to use interview questions someone else wrote 
and design shareable interviews that require the minimum of adaptation. If you choose the
names and object types listed below, your interview should be maximally compatible.

## Actors: variable names for various parties or people who might be named in an interview

Some common actors might be both singular or plural. Your template (and interview) should handle both situations with
an if/else statement.

* `client`: [Individual](https://docassemble.org/docs/objects.html#Individual)
* `clients`: [DAList](https://docassemble.org/docs/objects.html#DAList) of [Individuals](https://docassemble.org/docs/objects.html#Individual)
* `spouse`: [Individual](https://docassemble.org/docs/objects.html#Individual)
* `household`: [DAList](https://docassemble.org/docs/objects.html#DAList)of [Individuals](https://docassemble.org/docs/objects.html#Individual)
* `children`: [DAList](https://docassemble.org/docs/objects.html#DAList)of [Individuals](https://docassemble.org/docs/objects.html#Individual)
* `adverse_party`: [Person](https://docassemble.org/docs/objects.html#Person)
* `adverse_parties`: [DAList](https://docassemble.org/docs/objects.html#DAList)of [Persons](https://docassemble.org/docs/objects.html#Person)
* `advocate`: [Individual](https://docassemble.org/docs/objects.html#Individual)
* `judge`: [Individual](https://docassemble.org/docs/objects.html#Individual)
* `hearing_officer`: [Individual](https://docassemble.org/docs/objects.html#Individual)

## Attributes: information that you might gather about an actor
These attributes would commonly be attached to an actor. e.g., `client.jobs`, etc.
* incomes: [IncomeList](https://github.com/GBLS/docassemble-income)
* jobs: [JobList](https://github.com/GBLS/docassemble-income)
* vehicles: [VehicleList](https://github.com/GBLS/docassemble-income)
* real_estate: [IncomeList](https://github.com/GBLS/docassemble-income)
* assets: [IncomeList](https://github.com/GBLS/docassemble-income)
* expenses: [IncomeList](https://github.com/GBLS/docassemble-income)

## Entities: non-person entities that might be named in an interview

* `court`: Court

## Elements: legal elements that might be referenced in a template or interview

* `claims`
* `defenses`
* `affirmative_defenses`
* `counterclaims`