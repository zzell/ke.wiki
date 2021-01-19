### Deployment strategies									
https://thenewstack.io/deployment-strategies/

No downtime deployment is the practice of deployment that allows to have zero
downtime between versions, it has several implementations:

- Rolling deployment \
    When the new version is fully tested and ready for release, the instances 
    are slowly, one by one, rolled out to the active environment. This minimizes
    the probability of system failure.

- Blue/green deployment \
    Version B (green) is deployed alongside version A (blue) with exactly 
    the same amount of instances. After testing that the new version meets 
    all the requirements the traffic is switched from version A to version 
    B at the load balancer level.

- Canary deployment \
    A canary deployment consists of gradually shifting production traffic 
    from version A to version B. Usually the traffic is split based on 
    weight. For example, 90 percent of the requests go to version A, 10 
    percent go to version B.
    This technique is mostly used when the tests are lacking or not reliable or 
    if there is little confidence about the stability of the new release on the platform.
