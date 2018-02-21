Welcome to the CountLinesOfCode wiki!
prepare dev env't for microservice devlopment



4 Benifits of Microserces
=========================
1: Scale Indipendantly
2: Use Differnet Technology Stackes
3: Independent Deployments
4: Confilictting dependemcies
Service in Service fabric.
-----------------------
Service Type - defines the service ,like class
Named Service Instance - deployement of the service type,like an object

Application Upgrade 4 ways
==========================
In place Upgrade Options

1: Delete & Upload - very cheep but lose client request during down time
2: Rolling Upgrade - bring down swome instance from v1 to and upgrade v2


3: VIP SWap -Create an other VM  deploye v2 on new vm and direct Load 
   balance to point to v2 VM and delete if everything is Ok if not rollback to vm1 with v1l
4: Controlled Migration - uses Traffic Manager 

Service Remoting ->is a protocole like http and wcf
----
defaulte in implementing Service fabrics application
pros:    
---------------
   - automatic service address resolution
   - Establishing Connection retries
   - Error handling 
   - Strong typed
   - fast 
   - c# and java compatible
cone : don't use if
-----------
custom binary protocole
unknown external consumers
Protocole not supported by ASF
???????????????????????????
webpack
Command Query Responsiblity Segergation(CQRS)
--------------------------------------------

cluster 
----------
Consissts - all elements of the host of the app
          - multiple Nodes-> computer connected with networke
Chaos is used to Service fabrics
ReactJS
Observable
promises

Rest : Representational State Transfer
====
	- Architectural style for distributed system
        - Expose resources(State)(data) to clients
	- Resouces identified with a URI
RxJS - Reactive Extensions for JavaScript
---- - Library for composing asynchronous and 
       event based programs
     - Relies on Observable sequences
     - Used with Angular
Promise - An Opration that hasn't completed yes,
          but is expected in the future
        - used with async/defrred oprations
	- Can be hooked to a callback 
Observable - An Object that can be subscribed to by
             other Objects.
           - Can return multiple values over time - an 
             async data stream.
           - Event based way of getting data 

app.UseMvc(routs =>
{
  fouts.mapRoute( 
        namde:""
        template:"{Controller=Home}/{action=Index}/{id}");
       routs.MapSpaFallbackRout("spa-fallback, new {contorller="Home" action="Index"});
});
}


kendo drop down list in angular
-------------------------------

using dropdown list kendo control
--------------------------------
<div ng-controller= "welcome as vm">
1:
<div>
<Select kendo-drop-down-list
        k-Option-lable="'Select a computer..'"
        k-data-text-field="'name'"
        k-data-value-field="'id'"
        k-data-source="vm.Computers"></Select>
or 
2:
<div>
<Select kendo-drop-down-list
        k-Options="vm.computerOptions">
	k-on-change="vm.computerChange(kendoEvent)"
	ng-model="vm.SelectedComputer"
         </select>
   </div>
<div>
<h4 id="choice"ng-show="vm.ComputerChosen">
     You chose the {{vm.SelectedComputer}}
</h4>
</div>
</div>
-----------------------
using modal kendo contorol

<h2>Modal window</h2>
<div>
     <button class="k-button" ng-click="modal.center().open()">
	Open window
    </button>
<div kendo-window="modal"
	k-title="status"
        k-width="400"
	k-height="300"
	k-visible="false"
	k-pinned= "false"
	k-resizeable "true"
	k-modal= "true">

</div>
---------
using Grid controle

<h2> Data Source</h2>
<div ng-controller="dataSource as vm">
     <div kendo-grid
       k-data-source="vm.gridData"
       k-columns="vm.gridcolumns"
       k-selectable="true"
       k-on-change="Selected=data">
     </div>
   <P ng-show="selected">
	<label"Feature:" <input ng-model="Selected.feature" />
        <label"Details:" <input ng-model="Selected.Details" />
   </p>
   <button kendo-button ng-click="vm.update()">
      Update from code 
  </button>

(function()){
     'use strict';


	angular.module('app')
		.controller('dataSource',[dataSource]);

	function dataSource() {
		var vm=this;
		vm.activate=activate

		
		activate();

		function activate(){
			vm.gridData= new kendo.data.ObservableArray([
			{feature: "Disk",details:"256 MB" },
			{feature: "RAM",details:"16 GB" },
			{feature: "Monitor",details:"Thunderbolt" }
		      ]);
			vm.gridColumns= [
				{field: "feature",title:"Feature"},
				{field: "details",title:"Details"}
				
				]);
				vm.update=function(){
					vm.gridData[0].set("details","1TB");
				}
		
	     }
	 }
      })();
}
}
	
       






welecome.js  for 1
---------
(function(){

'use strict';


angular.module("app')
       .controler('welcome',[welcome]);


functiion welcome(){
	var vm = this;
	vm.activate=activate;
	
	activate();

	function activate(){

	vm.computers=[
		{name:"Macbook Pro",id=1},	
 		{name:"Mac Air",id=2},
		{name:"Macbook Pro",id=3},	
		{name:"Mac  Pro",id=3},		
        ]
    }
  }
})();

welecome2.js  for 2
---------
(function(){

'use strict';


angular.module("app')
       .controler('welcome2',[welcome]);


functiion welcome(){
	var vm = this;
         vm.computerChosen=false;
	 vm.selectedComputer = "";


	 vm.activate=activate;
	
	activate();

	function activate(){
		vm.ComputerOptions = {
		dataSource:{
			data:[
				{name:"Macbook Pro",id=1},	
 				{name:"Mac Air",id=2},
				{name:"Macbook Pro",id=3},	
				{name:"Mac  Pro",id=3},		
        		     ]
			},
			dataTextField: 'Name',
			dataValueField: 'id'
			optionLable : 'Select a Computer...'
			
   		     };
			
		     vm.ComputerChange = function(e){
			console.log(e.sender.text())
			vm.ComputerChosen =true;
			if(e.sender.text==="Select a computer...")
			{
			  vm.computerChosen = false;
			}
			
			}
     
  	           }
		})();

Kendo UI conroller
-Dropdown
-slider
-multi-select
-Date Picker
-Editor
-Forms validation
- progress bar
-------------------------
angular-kendo.js

user Authentication
---------------------
*create the userService in Separate Project

Create Project called Service
create an Interface

publice interface IUserService
{
  Task<bool> ValidateCredentials(string username,string password,out User user);
  Task<bool> AddUser(string username,string password);
}

public class User
{
  public User(string username)
  {
    Username=username;
  }
public string Username{get;}
}

add implementation class

public UserService:IuserService
{
   private IDictionary<string,(string passwordHash,User user)> _users =
   new IDictionary<string,(string passwordHash,User user)>();
   public UserService(IDictionary<string,string> users)
   {
	foreach(var user in users)
        {
            // you have to use hash like Bcrypt.Net-Next to hash
	   _users.Add(user.key.ToLower(),(BCrypt.Net.BCrypt.HashPassword(User.Value), new User(user.key)));
	}
   }

   Public Task<bool>ValidateCredentials(string userName,string password,out User user)
    {
	user = null;
       var key =username.ToLower();
       if (_Users.containsKey(key))
	{
	 var hash =_user[key].PasswordHash;
	 if(Bcrypt.Net.BCrypt.Verify(password.hash))
          {
              user =_users[key].user
	      return Task.FromResult(true);
          
           }
	}
       return Tsk.FromResult(false);	

    }

public Task<bool> AddUser(string username,string password)
{
   if(_users.containsKey(username.ToLower()))
    {
      return Task.FromResult(false);
     }
      _users.Add(username.ToLower(),(BCrypt.Net.BCrypt.HashPassword(password),new User(username));
     return Task.FromResult(true);
}

}

go startup file
on ConfigurService
//initialize
var user = new Dictionary<string,string> {{"Arega","Password"}};
services.AddSingleton<IUserService>(new UserService(user));

// Go the contorloller(AuthController)

public async Task<IActionResutl> SignIn(SignInModel model,string returnUrl=null)
{
  if(ModleState.IsValid)
   {
     User user;
     if(await _UserService.ValidateCredentials(model.username,model.password)
      await SignInUser(user.username);
     if(returnUrl !=null
	{
	   retun redirect(returnUrl);
	}
      return RedirctToAction("Index","Home");
   }
}

Publice async Task SignInUser(string username)
{
	var claims = new List<Claim> {
		new Claim(CalimTypes.NameIdentifier,username),
                new Claim("name",useranme)
	 
        };
     var identity = new ClaimsIdentity(claims, CookieAuthenticationDefaults.AuthenticationScheme,"name",null);
     var principal = new ClaimsPrincipal(identity);
    await HttpContext.SignInAsync(Principal);
}
Public async Task<IActionResult> SignOut()
{
  await HttpContext.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme);
  return RedirectToAction("Index" "Home");

}

to redirect to the apporpriate Url

use on the form asp-route-returnUrl="@context.request.Query["returnUrl"]"
eg
asp-route-returnUrl

sign Up form home.html
--------
<div class="Jumbotron">
  @if(User.Identity.IsAuthentictated)
   {
    <P>
    <a class="btn btn-lg btn-success" asp-controller="Auth" asp-action="SignUp">
       Sign Up
    </a>
     </P> 
   }
</div>

=======================================================
-> Generics
=======================
* allow code resuse with type safety
eg 

List<Rabbit> _rabits = new List<Rabbit>
{
  new Rabbit {Name:"kiki" },
  new Rabbit {Name:"titi"}
};

// Access

Rabbit r1 = new Rabbit {Name="Fluffy"}
Rabbit r2 = new Rabbit {Name="Muffy"}
Rabbit myRabbit = _rabbits[0];

Dictionary<string,Rabit> rabbits = new Dictionary<string,Rabbit>();
rabbits.Add(r1.Name,r1);
rabbits.Add(r2.Name,r2);

Rabbit result = rabbits["Fluffy"];

System.Collections.Generic
-HashSet<T> non Duplicatet Element
-List<T> like an array but dynamically resize itself
-Queue<T> - FIFO princeple
->Sack<T> -LifO -push and pop
->Dictionary<TKey, TValue>
+ Benefits Over System.Collections
-> Type safety
-> Performance (no boxing for values types)

-----Measure Performance of value Types eg


private static long CalculateSumOnArrayList()
{
   Stopwatch watch = new Stopwatch();
   watch.Start();
  List<int> list = new List<int>();
  for (int i = 0; i<ITERATIONS;i++)
    {
	list.Add(i);
    }
 for (int i=0;i<list.count;i++)
   {
   	int value= list[i];
    }
watch.Stop();
return watch.ElapsedMilliseconds;
}



private static long CalculateSumOnArrayList()
{
   Stopwatch watch = new Stopwatch();
   watch.Start();
  ArrayList list = new ArrayList();
  for (int i = 0; i<ITERATIONS;i++)
    {
	list.Add(i);
    }
 for (int i=0;i<list.count;i++)
   {
   	int value= (int)list[i];
    }
watch.Stop();
return watch.ElapsedMilliseconds;
}


static int ITERATIONS= 1000000;

=================================
 How we Create a Genric type?
=============================

Public Class MagicHat<T>
{
  Public void Add( T obj)
    {
	items.Add(obj)
    }
   List<T> items;
}

Public Class MagicHat<T>
{
  Public void Put( T obj)
    {
	items.Enqueue(obj)
    }
  public void T Pull()
   {
    return items.Dequeue();
   }
   Queue<T> items = new Queue();
}

===================

Generic Constraints and Generic Method
======================================
-> One or more restriction on the type parameter
- Force type to be struct or class
- force type to have public default constructor
- Force type to implement interface or drive from base class


class program
{
  static void Main(string[] args)
  
   MagicHat<Rabbit> hat = CreateHat<Rabbit>();
   hat.Fill();
   hat.Dissappear();
   console.ReadLine();
}

private static MagicHat<T> CreateHat<T>() where T:Class,IAmMagical,new()
{
  Type hatType = typeof(MagicHat<>);
  return Activator.CreateInstance(hatType.MakeGenericType(typeOf(T)) as MagicHat<T>;
}
=================
Generic Interface
=================

eg IEnumrable<T> ,IList
=======================
Generic Delegates
=====================
 ->useful for defining events
 -> .net includes Func<> Action<> and Predicate<>

Public void Add (TAnimal newAnimal)
{
  _animals.Add(newAnimal);
if(AnimalAdded !=null)
{
  AnimalAdded(this, new AnimalAddedEventArgs {Name= newAnimal.Name});
}
}
Public event EventHandler<AnimalAddedEventArgs> AnimalAdded;

C# 4.0 Default Parameters and Named parameters

---------------------------------------------------
Make your c# code More Object Oriented
============================================
	=>Avoid branching instrudtions
	-Replace branching with objects
	=> avoid loops
	-Build loops int sequential data structure
	=>Turning data structures into objects
	-Encapsulate operations in the data structure itself
=>Turning alogorithems into strategey objects
	-Replace strategies to modulate the algorithem
=>Treating some objects as simple values
	-Treat them as you treat numbers
	-This will simplify code and reduce bugs
=> Avoid null refernces
=>Avoiding multiway branching
=> Use LINQ to objects to replace loops

==========================
Collections
======================

-when ever possible use IEnumrable
-using composit patterren
-Methods shoud not see the painters as sequence
-Moethod shoud not know internal Logic
- Untangling structure from Operations on Bussiness Data
=> Name Classes the Same as You Talk
If talking about painters avoid presenting IEnumerable<Painter>
-Avoid artificial mapping between spoken language and code
- Keep the data structure manipulation in specialized class instead of client class
- and pass the spcialized class as paremter
=> If you have a complicated client class 
	-Creat a separate Specilized class 
	- Move  the Operation made to the specialezed class and consume that method
	on the client


eg

Class Painters
{
	private IEnumrable<IPainter> ContainedPainters {get;}
	public Painters (IEnumerable<IPainter> painters)  
           {
             this.ContainedPainters =painters.ToList();
             }
public Painters GetAvailable() =>
       new Painters(this.ContainedPainters.where(painter=>painter.IsAvailable));
Public IPainter GetCheapestOnne(doble sqMeters)=>
this.ContainedPainters.WithMinimum(painter=>painter.EstimateCompensations(sqMeters)):

//Client Class 

Class Program
{
  private static IPainter FindCheapestPainter(doble sqMeters,Painters)=>
  painters.GetAvailable().GetCheapestOne(sqMeters); // Chaining
  // Using IEnumrable and linqtoobject could simplify the code
//eg client class mehtod

Private Static IPainter WorkTogther(doble sqMeters,IEnumerable<IPainter> Painters)
{
   TimeSpan time = 
         TiimeSpan.FromHours(1/painters
                                      .where(painter =>painter.IsAvaiable)
				       .Select(painter=>painter.EstimatedTimeToPaint(sqMeters).TotalHours)
					.sum());
double cost =painter
		.where(painter =>painter.IsAvailable());
		.Select(Painter => 
                     painter.EstimatedCompensation(sqMeters)/		// Composit Pattern
                     painter.EstimateTimeToPaint(sqMetres).TotalHour*		// Hides a collectio of Objects of certain type
                      time.TotalHours)					// and Exposes the same Interface as a single
			.sum();						// object of the same type
	return new ProportionalPainters()
        {
	 TimePerSqMeter = TimeSpan.FromHours(time.totalhours/sqMeters,
	 DollarPerHour =Cost/Time.TotalHours
         };
}
                                        
}

// ==> Do not apply optimizations early 
// write simple code first.then use it
Optimize only if consuming leads to poor performance.

==> Constructor is implementation detail
==>Constructor does not take part in public interface
== Having a custom collectio
   - the goal is to encapsulate the concept of a collection
    - caller don't have to know how to manipulate objects
--Constraint Generic Type
--Mother Class

class PainterGroup:IPainer

{
 pubblic  bool IsAvailable =>this.Painters.Any(painter=>painter.IsAvailabale);
 public IEnumerable<IPainter>Painters{get;}
 Public PaintGroup(IEnumerable<ProportionalPianter>painters)
  {
	this.Painters =painters.Tolist();
}
  Private Ipainter Reduce(double sqMeters)
  {
	 TimeSpan time = 
         TiimeSpan.FromHours(1/this.Painters
                                      .where(painter =>painter.IsAvaiable)
				       .Select(painter=>painter.EstimatedTimeToPaint(sqMeters).TotalHours)
					.sum());
double cost = this.Painter
		.where(painter =>painter.IsAvailable());
		.Select(Painter => 
                     painter.EstimatedCompensation(sqMeters)/		// Composit Pattern
                     painter.EstimateTimeToPaint(sqMetres).TotalHour*		// Hides a collectio of Objects of certain type
                      time.TotalHours)					// and Exposes the same Interface as a single
			.sum();						// object of the same type
	return new ProportionalPainters()
        {
	 TimePerSqMeter = TimeSpan.FromHours(time.totalhours/sqMeters,
	 DollarPerHour =Cost/Time.TotalHours
         };
}
}


}

}


eg client class mehtod

//Let us refract the above method couse Reduce Method has 3 jobs 
// Rename the PaintGroup Class to CompositPainter

Class CompositPainter<TPainter>:IPainter
	Where TPainter:IPainter
{
	pubblic  bool IsAvailable =>this.Painters.Any(painter=>painter.IsAvailabale);
  	public IEnumerable<TPainter>Painters{get;}
	private Func<double,IEnumerable<TPainter>,IPainter>Reducde{get;}
 	Public CompositPainter(IEnumerable<TPianter>painters,
				Func<double,IEnumerable<TPainter>,IPainter> reduce)
 	 {
		this.Painters =painters.Tolist();
		this.Reduce=reduce;
	}
	
	public TimeSpan EstimateTimeToPaint(double sqMeters) =>
		this.Reduce(sqMeters, this.Painters).EstimateTimeToPaint(sqMeters);
	public double EstimateComponsation(double sqMeters) =>
		this.Reduce(sqMeters, this.Painters).EstimateComposation(sqMeters);

// add utility class

Static class CompositFactories
{
  Public static IPainter CreateCheapestSelector(IEnumerable<IPainter>Painter)=>
             new CompositPainter<IPainter>(painters,
                 (sqMeters,sequence)=>new Painters (sequence).GetAvailable().GetCheapestOne(sqmeters));
                  
  Static IPainter CreateGroup(IEnumerable<ProportionalPainter> Painter) =>
 
    new CompositPainter<ProportionalPainter>(painters, (sMeters.sequence) =>
	{
	  TimeSpan time = 
         TiimeSpan.FromHours(1/sequence
                                      .where(painter =>painter.IsAvaiable)
				       .Select(painter=>painter.EstimatedTimeToPaint(sqMeters).TotalHours)
					.sum());
double cost = sequence
		.where(painter =>painter.IsAvailable());
		.Select(Painter => 
                     painter.EstimatedCompensation(sqMeters)/		// Composit Pattern
                     painter.EstimateTimeToPaint(sqMetres).TotalHour*		// Hides a collectio of Objects of certain type
                      time.TotalHours)					// and Exposes the same Interface as a single
			.sum();						// object of the same type
	return new ProportionalPainters()
        {
	 TimePerSqMeter = TimeSpan.FromHours(time.totalhours/sqMeters,
	 DollarPerHour =Cost/Time.TotalHours
         };	
	
	}
}	
}

}

-Composit Pattern
 -Container Exposes the same interface as it contained elements
-Construct a special mapping fn
-Maps many objects into a single object of the same kind

class CombiningPainter<TPainter>:CompositePainter<TPainter>
	where TPainter :IPainter
private IPainter Combine(double sqMeters,IEnumerable<TPainter>painter)
{
	IEnumerable<TPainter> availablePainter = Painters.where(painter=>painter.IsAvalable);
   	//IEnuerable,Tuple<IPainter,double>> Schedule =this.Scheduler.Schedule(SqMeters, availablepainters);  
   	IEnuerable<PaintingTask<TPainter>> Schedule =this.Schedulework(SqMeters, availablepainters);
	TimeSpan time = schedule,Max(tuple =>tuple.Item.EsimateTimeTopaint(tuple.Item2));
	double cost =schedule.sum(tuple=>tuple.Item1.EstimateCompensation(tuple.Item2);
     return new ProportionalPainter()
     {
	 TimeperSqMeter = TimeSpan.FromHours(time.TotalHours/sqMeters),
	 DollarsperHour = cost/time.TotalHours
  };

	}
}

Removing Tuple
//create Separte class

class PaintingTask<TPainter>where TPainter:IPainter
{
	public TPainter Painter {get;}
        public double SquareMeters {get;}
public PaintingTask(TPainter painter,double sqMeteres)
{
   this.Painter =Painter;
   this.SquareMeters=sqMeters;
}
}	  
}

// Dealing with Future Requiement
=>Don't change existing class when a requierment is changed or add
=> Add one More class to the design Instead
=>Replace objects at run time to select implementation or the other
-change in code causes bugs in features that used to work fine
Try not to change code add new class instead
//Template Method Strategic Object

Aliasing Bug
=>To prevent Aliasing bug Use Property Geters only  C#6 feature
 - Use constructer only to set value 
 - Do not allow the Properties to be set other than the constructer initiation
eg

public Class Moneyamount
 {
	public decimal Amount{get;}
	public string CurrencySymoble {get;}
	
	Public MoneyAmount(decimal amount,string currencysymbole)
	{
		this.Amount=amount;
		this.Currencysymbole=currencysymbole;
	}

	public override string ToString() =>$"{this.Amount){this.Currencysymbole}";
 }

=>working with Immutable class
=================================
IOC,DIP,DI
================================
-Design principle-provide high level guide lines to design better software .
  -recommned certain best practices but donot provide any specific implementation details
-Design patterns - provid low level implementation for common oo problems
-Inversion of control(IOC) - is a design principle -recomends inversion of differnt kinds of controls in oo design
-to achive loose coupling b/n classes

Dependency Inversion Principle(DIP) -also used to achiev loose coupling b/n class
-DIP suggests that high level modules should not depend on low level modules
 -both should depend on Abstraction
-Dependency Injection(DI) -is a design pattern which implements IOC principles to invert the creation of
 dependent objects
IOC container is a framework to manage automatic dependency injection


Serialization

// Create the person  
02.Person myself = new Person  
03.{  
04.    ID = 123,  
05.        Name = "Afzaal Ahmad Zeeshan",  
06.        Gender = true,  
07.        DateOfBirth = new DateTime(1995, 08, 29)  
08.};  
09.  
10.// Serialize it.  
11.string serializedJson = JsonConvert.SerializeObject(myself);  
12.  
13.// Print on the screen.  
14.Console.WriteLine(serializedJson);

Deserialization

string data = "{\"ID\": 123,\"Name\": \  
02."Afzaal Ahmad Zeeshan\",\"Gender\":   
03.true, \"DateOfBirth\": \"1995-08-29T00:00:00\"}";  
04.I used the following code to deserialize the JSON document.  
05.    // Serialize it.  
06.Person obj = JsonConvert.DeserializeObject < Person > (data);  
07.  
08.// Print on the screen.  
09.Console.WriteLine(obj.ID); 

an other way


dynamic obj = JsonConvert.DeserializeObject(data);  
or 

var listOfObjects = JsonConvert.DeserializeObject<List<Person>>(data); 
02.  
03.Console.WriteLine(obj.ID);  
