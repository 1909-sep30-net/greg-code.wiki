XUnit Testing - The Pieces
* A method or short _section of code to test_ (ex: public void Add(string item) in StringSequence.cs)
* A _test method_ whose name reflects the test to be performed (ex: public void AddShouldAdd(string item) in StringSequenceTests.cs)
* An _attribute_ - either [Fact] or [Theory] - which determines the kind of test to perform. SEE BELOW for a definition of each
* An **arrange** section of code when is necessary preparation to test behavior (ex: var seq = new StringSequence();)
* An **act** section of code which actually tests the behavior (ex: seq.Add(item);)
* An **assert** section of code with uses the Xunit.Assert._() method to check that the behavior was expected, and passes or fails the test accordingly.



***
* [Fact] - The Test method has no parameters, and all needed data to run the test exists in the test method body. 
*    ex: public void AddShouldAddInConsistentOrder()
*    seq declared in arrange
*    "abc" added in act
*    Assert.Equal(expected: "abc", actual: seq[0]);
* [Theory] - The Test method has a parameter, and a list of different possible inputs for that parameter cycle through, running the test method multiple, separate times.
*    ex: public void AddShouldAdd(string item)
*    seq declared in arrange
*    item is a parameter whose value comes from the [InlineData] list above the method
*    Assert.Equal(expected: item, actual: seq[0]);