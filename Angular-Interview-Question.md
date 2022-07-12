What is the difference between pipe and Directives?
Why can't we use Directive's in place of pipes?

What are Directive HostListners and HostEvents?

What area the Why to share Data between Angular Componets?

Which is the best why to share data in sibling components Service or State Management tool.?


What is the difference between Observable and a Subject in rxjs?

**Observables**

* They are cold: Code gets executed when they have at least a single observer.
* Creates copy of data: Observable creates copy of data for each observer.
* Uni-directional: Observer can not assign value to observable(origin/master).
* The code will run for each observer . If its a HTTP call, it gets called for each observer.
* if its a service we want to share among all the components, it wont have latest result all new subscribers will still subscribe to same observable and get value from scratch
* Unicast means can emit values from the observable not from any other component.

**Subject**

* They are hot: code gets executed and value gets broadcast even if there is no observer.
* Shares data: Same data get shared between all observers.
* bi-directional: Observer can assign value to observable(origin/master).
* If are using using subject then you miss all the values that are broadcast before creation of observer. So here comes Replay Subject
* multicast, can cast values to multiple subscribers and can act as both subscribers and emmitter