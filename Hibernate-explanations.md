In order to persist the localized peak names also for annotations, the Data type needs to be an ArrayList. However, using ArrayList in Annotation as well as in Peak caused the following error:

`org.hibernate.loader.MultipleBagFetchException: cannot simultaneously fetch multiple bags`

Here's the solution form StackOverflow:
https://stackoverflow.com/questions/4334970/hibernate-cannot-simultaneously-fetch-multiple-bags

Solution:
`@LazyCollection(LazyCollectionOption.FALSE)`

