### Definition of BBD


    Scenario: an example of the user using the system, with all relevant components in place rather than mocked out. May be automated and used as an acceptance test, but the conversations between business, testers and devs are the most important aspect of BDD. Often created using the Given / When / Then template, sometimes in tools which allow for natural language capture such as Cucumber or JBehave.

    Integration test: Crosses the boundary of two components, and usually used to check the integrity of integration of those components. For instance, may be used to send messages back and forth between the client and server layers of a web interface, or to check database bindings with Hibernate, etc.. Does not necessarily involve the full stack. A scenario could be considered a particular kind of integration test. BDD doesn't really apply for most non-scenario integration tests, though you could still conceivably use the Given / When / Then template.

    Unit test: An example of a consuming class using another class, usually with collaborators mocked out. May also be an example of how a consuming class delegates work to its collaborators. That's how we talk about it in BDD, anyway (you can do BDD at both levels). Can also use the Given / When / Then syntax.

    Story: A slice through a feature to allow us to get faster feedback. The behavior of a feature may be illustrated with several scenarios, and these can also be used to help slice up the feature. Often illustrated with the As a... I want... So that... template, or the In order to... as a... I want... template of Feature Injection.

    Feature: Features represent the way in which users will use the capabilities we’re giving them. This is the stage in which we start defining the concrete implementation and UI. A feature may be a web page, part of a web page, a module in a windows UI, part of an app, etc.

    Capability: Something a user can achieve with the system, or which the system can achieve. Ie: A user can book a trade, the system is secure enough to withstand hackers. Phrasing scenarios at this level helps them be independent of the UI and keeps them in the language of the business.

### BBD tools-Cucumber
ich gucke mal
### 1. PostDownload
Testing that post Download Endpoint
### 2.CreateDownloadCompleted
Start download with a post download endpoint, and wait a time interval of 50 seconds, then start the twice post download endpoint. Testing, whether a download .zip has been completed.

2. getDownloadContent
### Testing that get download contend endpoint
### CheckDownloadContent
Start download with a post download endpoint, and wait a time interval of 50 seconds, then get download content endpoint. Testing, whether a .zip content can be obtained. 

3.getDownloadSatus
### Testing that get download status
### CheckDownloadStatus
Start download with a post download endpoint, and wait a time interval of 50 seconds, then get download Satus. Testing, whether get download status return valid endpoint 


