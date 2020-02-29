# 3.0.2 (29/02/2020)

## Improvements

* Added Stateless Service relay worker for Service fabric projects

# 3.0.0 (18/01/2020)

## Improvements

* Upgraded to .NET 4.7.2 and .NetStandard 2.0

# 2.0.1 (04/08/2018)

## Improvements

* Upgraded to ServiceStack 5.5.0.

# 2.0.0 (03/11/2018)

## Improvements

* Upgraded to .NET 4.6.2
* Upgraded to ServiceStack 5.4.0.
* Removed signed and unsigned assemblies, and replaces with a single signed version, following signing conventions from ServiceStack.

# 1.8.0 (11/08/2018)

## Improvements

* Upgraded to ServiceStack.Webhooks version 1.11.0.

# 1.7.5 (04/12/2017)

## Improvements

* Upgraded to ServiceStack.Webhooks version 1.10.5.
* Included `EventId` in stored delivery results

# 1.7.3-4 (03/12/2017)

## Improvements

* Most components that use `IAppSettings` now do it every use. (to support for example, multi-tenancy scenarios)

# 1.7.1-2 (22/03/2017)

## Fixes

* Fixed `CloudSettings` to load different values from configuration (i.e. Integer values)

# 1.6.0 (15/03/2017)

We now produce both signed and unsigned assemblies to different packages: ServiceStack.Webhooks.Azure and ServiceStack.Webhooks.Azure.Signed.

# 1.5.1 (14/03/2017) (deleted)

Upgrade to ServiceStack.Webhooks v1.6.0 and strong-named signed all assemblies.

# 1.4.0 (09/03/2017)

Significant upgrade to ServiceStack.Webhooks 1.5.1, which refactored a bunch of core classes and interfaces, and supports delivery results.

## Improvements

* Now reports deliver results back to `SubscriptionService`

## Breaking Changes

* Renamed some configuration strings in Cloud configuration.

# 1.3.0 (04/03/2017)

Marks the first release after splitting '[ServiceStack.Webhooks.Azure](https://github.com/jezzsantos/ServiceStack.Webhooks.Azure)' package from the core package [ServiceStack.Webhooks](https://github.com/jezzsantos/ServiceStack.Webhooks), as two independent github repos.

(Project began: 04/03/2017 @ version 1.3.0 after splitting from [ServiceStack.Webhooks](https://github.com/jezzsantos/ServiceStack.Webhooks))