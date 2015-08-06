# Introduction

New to Rocks? In this page, we'll cover the essentials of what Rocks can do so you can get up to speed on the API with little effort. We'll go through creating mocks and how you handle methods, properties and events. We'll show what "makes" are and where they're useful. We'll illustrate how you can use options with your mocks to debug the generated code. We'll also demonstrate how you can test asynchronous code. We'll finish the conversation by showing how you can pre-generate mocks.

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

{TODO: Finish}

### Method Call Counts

{TODO: Finish, note that this works with properties as well}

### Implementing Handled Methods

{TODO: Finish}

### Passing Constructor Arguments to a Mock

{TODO: Finish}

### Mocking Generic Methods

{TODO: Finish}

### Mocking Methods with ref/out Parameters

{TODO: Finish}

### Mocking Properties

{TODO: Finish}

### Mocking Indexers

{TODO: Finish}

### Mocking Events

{TODO: Finish}

## Using Makes

{TODO: Finish}

## Using Options

{TODO: Finish}

## Handling Asynchronous Code

{TODO: Finish}

## Pre-Generating Mocks

{TODO: Finish}
