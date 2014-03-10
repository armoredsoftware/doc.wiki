#### ArmoredSoftware Telecon Telecon with Ed - Mon Mar 10 14:15:08 CDT 2014

#### Participants

* Perry, Ed

#### Agenda

* Catchup

#### Notes

* Ed is looking at potential applications
  * Working with internal big-data providers
* Thoughts on applications
  * Flip the big data idea from moving processes from Baltimore to
    date to moving processes from outside to Baltimore
  * Trust in multiple processes access the same data
	* Mututal attestation among users
	* Multiple security levels by multiple users
	* Discovering bad emergent properties
  * Accessing secure VMs running on a common infrastructure
	* Kind of lame, but on target
	
----

#### Meeting Notes - 4 March 2014 - 10:14 AM

#### Participants

* Perry, Leon, Andy, Prasad, Justin

#### Agenda

* Weekly status meeting

#### Notes

* production cluster is up
	* Xen is installed
	* no OpenStack for the time being
	* move to 4.3 likely to be our responsibility
* stub domain is performing measurement
	* Talking to hypervisor
	* vchan sets up shared pages and uses XSM
* Discussed access control and how XSM uses it
	* we will need to implement access control, but will not make contributions here
	* domain specific language for trust will need to account for this
* Discussed MiniOS and what stub domains do
* discussed using Haskell in VMs
	* Runtime for Haskell is big
	* need a lightweight Haskell platform
* getting started with monitoring in the JVM
	* We decided this would be our first target - Looking a virtual execution is simpler
	* will make queries of the running JVM to perform measurement
	* task requesting measurements from running processing
	* starting with system calls
	* modifying the hotspot JVM
* Haskell model for the armor
	* Using blogger to record work
	* request response monad for interactions - just a transliteration
	* moving up in abstraction to CCI - used by cloud Haskell

#### Questions

* Need to understand what our development targets are
	* MiniOS for stub domains 
	* CirrOS for lightweight domains
	* CentOS or Fedora 20 for full-blown domains
* what is the abstraction level of the measurement request?
	* define the interface between protocol and low level calls
	* need to understand what the next 

#### My Actions

#### Others Actions

---

#### Meeting Notes - 18 February 2014 - 10:30 AM

#### Participants

* Andy, Prasad, Leon, Perry

#### Agenda

*

#### Notes

* Andy suggested starting working on protocol definition by modeling the architecture
	* Will block out the architecture
	* Identify missing elements in the architecture document
	* Abstract definition of data structures
* Define measurements
	* Identify specific measurement targets
		* genome client 
		* web services
		* contact ed for concrete examples
	* define measurements for those targets

#### Questions

#### My Actions

* Contact Ed for concrete examples - *entered*

#### Others Actions

---

## Meeting Notes

#### Meeting Notes - 11 February 2014 - 10:00 AM

#### Participants

* Perry, Andy, Prasad

#### Agenda

* Monthly inputs - All
* Hiring and Spending - All
* Demonstration definition - All
* Architecture modeling - All
* Meeting with sponsor - Perry
* [To Do list](todo) review - All

#### Notes

* Hiring is going well
* Need to establish a lab culture
	* Community first 
	* Andy suggests a meeting with students
* Scheduling of sponsor meeting is ongoing 
* development infrastructure
	* Hardware - 8 compute nodes on main cluster, 3 in Leon's cluster
	* Software - 


#### Questions

#### Actions

* Schedule initial technical meeting with students - *entered*
* Principles paper is required for meeting - *entered*

---

#### Meeting Notes - 21 January 2014 - 10:00 AM

#### Participants

* Perry, Andy, Prasad, Leon, Justin, Jason

#### Agenda

* [To do list](todo) review - All
* Cloud setup - Leon 
* Capability briefing - Perry
* Architecture modeling - Andy
* Demonstration definition - Perry
* Meeting with sponsor - Perry
* Hiring - All

#### Notes

* Andy found something called Cloud Haskell
	* Erlang in Haskell - lightweight threads in Haskell
	* Useful for communications in Haskell
	* how does this integrate with IVC?
* Hiring
	* Offers out
	* SELF
* Capability briefing
	* Ed and perry are working in this
	* standard presentation for all to carry

#### Questions

#### Actions
