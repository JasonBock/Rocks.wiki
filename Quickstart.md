# Introduction

New to Rocks? In this page, we'll cover the essentials of what Rocks can do so you can get up to speed on the API with little effort. We'll go through creating mocks and how you handle methods, properties and events. We'll show what "makes" are and where they're useful. We'll illustrate how you can use options with your mocks to debug the generated code. We'll also demonstrate how you can test asynchronous code. We'll finish the conversation by showing how you can pre-generate mocks.

Remember that this is just a quickstart. You can always browse the tests in source to see specific examples of a case that may not be covered in detail here.

## Creating Mocks

There's a lot of scenarios that can be encountered when you want to create a mock. In this section we'll cover all of them.

### Mocking Simple Methods

Creating a mock in Rocks is pretty easy. Let's say you have an interface defined like this:

	public interface IAmSimple
	{
		void TargetAction();
		int TargetFunc();
	}

Here's how you create the mock, define its expected interactions, use the mock, and verify the expectations:

	var rock = Rock.Create<IAmSimple>();
	rock.Handle(_ => _.TargetAction());
	rock.Handle(_ => _.TargetFunc()).Returns(44);

	var chunk = rock.Make();
	chunk.TargetAction();
	var result = chunk.TargetFunc();

	rock.Verify();

Note that all mocks generated with Rocks are strict. That is, if you didn't set up an expectation for the `TargetAction()` call via `Handle()`, the `Verify()` call would fail.

### Parameter Verification

If your method has parameters, there are a couple of ways you can set up expectations on what should be passed into the method. Here's an interface with a method that takes an integer:

	public interface IHaveParameterExpectations
	{
		void Target(int a);
	}

You can verify that `Target(`) will be called with an exact value by passing in that value during the `Handle()` call:

	var rock = Rock.Create<IHaveParameterExpectations>();
	rock.Handle(_ => _.Target(44));

	var chunk = rock.Make();
	chunk.Target(44);

	rock.Verify();

If you don't care what the value is, you use `Arg.IsAny<>()`:

	var rock = Rock.Create<IHaveParameterExpectations>();
	rock.Handle(_ => _.Target(Arg.IsAny<int>()));

	var chunk = rock.Make();
	chunk.Target(44);

	rock.Verify();

If you want to specify logic to validate the given value, you use `Arg.Is<>()`:

	var rock = Rock.Create<IHaveParameterExpectations>();
	rock.Handle(_ => _.Target(Arg.Is<int>(a => a > 20 && a < 50)));

	var chunk = rock.Make();
	chunk.Target(44);

	rock.Verify();

You can also specify multiple expectations:

	var rock = Rock.Create<IHaveParameterExpectations>();
	rock.Handle(_ => _.Target(Arg.Is<int>(a => a > 20 && a < 50)));
	rock.Handle(_ => _.Target(10));

	var chunk = rock.Make();
	chunk.Target(44);
	chunk.Target(10);

	rock.Verify();

### Method Call Counts

You may want to verify that code under test calls a method a specific number of times. You can do that by specifying an expected call count:

	var rock = Rock.Create<IAmSimple>();
	rock.Handle(_ => _.TargetAction(), 2);

	var chunk = rock.Make();
	chunk.TargetAction();
	chunk.TargetAction();

	rock.Verify();

This also works with multiple expectations:

	var rock = Rock.Create<IHaveParameterExpectations>();
	rock.Handle(_ => _.Target(44), 2);
	rock.Handle(_ => _.Target(22), 3);

	var chunk = rock.Make();
	chunk.Target(22);
	chunk.Target(44);
	chunk.Target(22);
	chunk.Target(44);
	chunk.Target(22);

	rock.Verify();

We haven't covered properties yet, but this works with them as well.

### Implementing Handled Methods

You can provide a lambda that will be called when a method is invoked so you can do things like capture method argument values:

	var value = 0;

	var rock = Rock.Create<IHaveParameterExpectations>();
	rock.Handle<int>(_ => _.Target(Arg.Is<int>(i => i > 10)), 
		a => value = a);

	var chunk = rock.Make();
	chunk.Target(44);

	rock.Verify();

Note that you must use a generic version of `Handle()` to specify the argument types for the lambda.

### Returning Values

If a method returns a value, you can use the `Returns()` method on the `MethodAdornments` object that is returned from the `Handle()` method:

	var rock = Rock.Create<IAmSimple>();
	rock.Handle<int>(_ => _.TargetFunc()).Returns(44);

	var chunk = rock.Make();
	var x = chunk.TargetFunc();

	rock.Verify();

### Passing Constructor Arguments to a Mock

If you want to mock a class with virtual members where the class only has constructors with multiple arguments, you can do it. You pass the constructor arguments to `Make()`. Here's an example:

	public class MockedClass
	{
		public MockedClass(int value) { }

		public virtual void Target() { }
	}

	// ...

	var rock = Rock.Create<MockedClass>();
	rock.Handle(_ => _.Target());

	var chunk = rock.Make(new object[] { 44 });
	chunk.Target();

	rock.Verify();

### Mocking Generic Methods

If generics are in play, Rocks can handle that:

	public interface IHaveGenerics<T>
	{
		void Target<Q>(T a, Q b);
	}

	// ...

	var rock = Rock.Create<IHaveGenerics<string>>();
	rock.Handle(_ => _.Target<int>("a", 44));

	var chunk = rock.Make();
	chunk.Target("a", 44);

	rock.Verify();

### Mocking Methods with ref/out Parameters

Methods with either `ref` or `out` parameters are somewhat tricky to handle. You have to set up a delegate to make it work. The reason why is because Rocks uses `Action` and `Func` a lot to set up all the expectations and whatnot, and you can't specify methods with either one of them that have a `ref` or `out` parameter. So, here's how you do it. First, let's define the interface to mock:

	public interface IHaveRefs
	{
		void Target(ref int a);
	}

Now we need to define a delegate for this method and a target for the delegate:

	public delegate void RefTargetDelegate(ref int a);

	private static void RefTarget(ref int a) { }

Finally, we can create the mock:

	var a = 1;

	var rock = Rock.Create<IHaveRefs>();
	rock.Handle(_ => _.Target(ref a), 
		new RefTargetDelegate(Quickstart.RefTarget));

	var chunk = rock.Make();
	chunk.Target(ref a);

	rock.Verify();

Admittedly, this is somewhat crude, but it does get around the `Action` and `Func` limitations. Usually there aren't a lot of methods that have `ref` and/or `out` parameters so this shouldn't be a common thing to do in code.

As a side note, it would be nice to create a VS extension for Rocks where the developer could get a context menu option for a method that has a `ref` or an `out` and automatically generate the delegate and target method for them. There's an [issue](https://github.com/JasonBock/Rocks/issues/28) in the Rocks issues list if anyone wants to grab it and work on that :).

### Optional Arguments

If your method has optional arguments, you can handle them just like other arguments by specifying an exact value, or via a `Func<T, bool>` evaluation function. You can also use `Arg.IsDefault()` if you want to use the default argument no matter what it is (or if it changes in the future). Here's what that looks like:

	public interface IHaveOptionalArguments
	{
		void Target(int a, string b = "b", long c = 44);
	}

	// ...

	var rock = Rock.Create<IHaveOptionalArguments>();
	rock.Handle(_ => _.Target(22, Arg.IsDefault<string>(), Arg.IsDefault<long>()));

	var chunk = rock.Make();
	chunk.Target(22);

	rock.Verify();

### Mocking Properties

Handling properties with expressions is kind of a pain. Thankfully, C#6 added `nameof()`, which makes it safer to do what needs to be done in Rocks. Here's an interface with a property:

	public interface IHaveAProperty
	{
		string GetterAndSetter { get; set; }
	}

Here's how you set up the expectation:

	var rock = Rock.Create<IHaveAProperty>();
	rock.Handle(nameof(IHaveAProperty.GetterAndSetter));

	var chunk = rock.Make();
	chunk.GetterAndSetter = Guid.NewGuid().ToString();
	var value = chunk.GetterAndSetter;

	rock.Verify();

If the name of the property would change via a refactor, this code would still work. Note that you can also set up callback and expected call counts just like you can with methods.

### Mocking Indexers

Indexers are not something a lot of .NET developers use, but if you do, you can mock them in Rocks:

	public interface IHaveIndexer
	{
		string this[string a] { get; set; }
	}

	// ...

	var indexer1 = Guid.NewGuid().ToString();
	var indexer1SetValue = Guid.NewGuid().ToString();
	var returnValue = Guid.NewGuid().ToString();
	string setValue = null;

	var rock = Rock.Create<IHaveIndexer>();
	rock.Handle(() => indexer1, _ => returnValue, (i1, value) => setValue = value);

	var chunk = rock.Make();
	var propertyValue = chunk[indexer1];
	chunk[indexer1] = indexer1SetValue;

	rock.Verify();

The first expression sets up the expectation of what the indexer value will be. The other two functions specify how the getter and setter should be handled.

Rocks has an artificial limit of being able to handle indexers with up to 4 parameters using this approach. It's rare enough to see classes with an indexer in place, even less so an indexer that has more than 1 parameters. If you run into a case with an indexer you want to mock that has a bunch of, there is an override of `Handle()` that takes a parameter of type `Expression<Func<object[]>>`. Hopefully you never run into this!

### Mocking Events

If there's an event on the mock, you can raise it as part of a member's usage:

	public interface IHaveAnEvent
	{
		event EventHandler TargetEvent;
		void Target(int a);
	}

	// ...

	var rock = Rock.Create<IHaveAnEvent>();
	rock.Handle(_ => _.Target(1))
		.Raises(nameof(IHaveAnEvent.TargetEvent), EventArgs.Empty);

	var wasEventRaised = false;
	var chunk = rock.Make();
	chunk.TargetEvent += (s, e) => wasEventRaised = true;
	chunk.Target(1);

	rock.Verify();

## Using Makes

There are times where your mock needs to return a value where you want to ensure that the return value is a specific instance. As you've seen with these Rocks examples, you always do `Rock.Create()`, set up expectations, and then call `Make()`. If you need a mock with no expectations, you create a "make" via a call to `Rock.Make()`:

	public interface IValue { }

	public interface IProduceValue
	{
		IValue Produce();
	}

	public class UsesProducer
	{
		private readonly IProduceValue producer;

		public UsesProducer(IProduceValue producer)
		{
			this.producer = producer;
		}

		public IValue GetValue()
		{
			return this.producer.Produce();
		}
	}

	// ...

	var value = Rock.Make<IValue>();

	var producer = Rock.Create<IProduceValue>();
	producer.Handle(_ => _.Produce()).Returns(value);

	var uses = new UsesProducer(producer.Make());

	var producedValue = uses.GetValue();

	// producedValue and value are the same references.

Notice that makes do no have any expectations set up on them so they can't be verified. If you call a method on a make that returns a value, it'll return the default value of the return type (same thing applies for getters on properties).

## Using Options

When you create a mock, you have some options available to you to control what happens during mock generation. The `Options` class, which is passed into one of the overloads of `Rock.Create()`, has a number of values that can passed into the `Options` constructor:

* **`caching`** - The mock type generated for a given type is cached by default (`CachingOptions.UseCache`). If you want, you can make a mock type for every instance of a given type by specifying `GenerateNewInstance`. Note that a "make" is always cached, even if you specify otherwise.
* **`codeFile`** - Because Rocks uses the new Compiler APIs to generate the mock, a block of C# is generated that represents the mock, which is passed to the compiler. By default, `CodeFileOptions.None` is used, but if you want to see the generated code (and step into it if debugging is turned on), specify `CodeFileOptions.Create`.
* **`level`** - The default is `OptimizationSettings.Release`, but if you want to debug the mock code, use `OptimizationSettings.Debug`.
* **`serialization`** - If you want to serialize a mock, you can specify `SerializationOptions.Supported`. Otherwise, the default is `SerializationOptions.NotSupported`.
* **`allowWarnings`** - Normally Rocks will not let a mock and its underlying code be generated with compiler warnings (i.e. `AllowWarnings.No`), but if for some reason you run into a scenario where the mock is failing because of a warning that you find acceptable to ignore, set this to `AllowWarnings.Yes`.

## Handling Asynchronous Code

If your mock returns a `Task`, or you're using that returned value with `async/await`, you can create mocks that will allow you to test it, either by returning a completed task, or an asynchronous lambda. Here's code that illustrates both options:

	public interface IAmAsync
	{
		Task<int> GoAsync();
	}

	public class UsesAsync
	{
		private readonly IAmAsync amAsync;

		public UsesAsync(IAmAsync amAsync)
		{
			this.amAsync = amAsync;
		}

		public async Task<int> RunGoAsync()
		{
			return await this.amAsync.GoAsync();
		}
	}

	// Completed task option...

	var rock = Rock.Create<IAmAsync>();
	rock.Handle(_ => _.GoAsync()).Returns(Task.FromResult<int>(44));

	var uses = new UsesAsync(rock.Make());

	rock.Verify();

	// Asynchronous lambda option...
	var rock = Rock.Create<IAmAsync>();
	rock.Handle(_ => _.GoAsync()).Returns(
		async () =>
		{
			await Task.Yield();
			return 44;
		});

	var uses = new UsesAsync(rock.Make());

	rock.Verify();

## Pre-Generating Mocks

Rocks has the capability to pre-generate mocks. That is, you can give Rocks an assembly and it'll generate a mock for every type that can have a mock. This feature is somewhat primitive in that there's no elegant way to handle naming collisions or tell Rocks to create custom types composes of complex inheritance relationships among a number of types, but the core feature is there. There's also a MSBuild task in Rocks so you can add it to a project and run it as a post-build step to always create the generated assembly after the targeted assembly is built. Here's code that shows how this works to generate all types from the assembly that contains `System.Object`:

	var mockAssembly = new RockAssembly(typeof(object).Assembly).Result;

## Pointer Types

Rocks can't mock methods with pointer types. So if you have an interface like this:

	public unsafe interface IHaveReturnPointers
	{
		void DoSomething();
		void TakeAPointerBecauseReasons(int* ptrToSomething);
		int* ReturnAPointerBecauseReasons();
	}

You'll see all the methods show up in the `Handle()` overloads, but only `DoSomething()` will work. The other methods will cause exceptions. If analyzers are ever added for Rocks, one will be added to flag any handlers to methods that have pointer types as errors.

Also, there is no plan to add support for this in the future.

# Conclusion

You've now seen the majority of cases that Rocks can handle. There are other scenarios that Rocks can address as well - e.g. members that use pointer types - so remember to look at the test suite in source code to see if there's an example for something you're looking to do that wasn't covered here. Happy coding!
