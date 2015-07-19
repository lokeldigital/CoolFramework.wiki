#Containers With Separation of Concerns

Consider two examples, one with little separation where the code using the container clearly must know what kind of container it is and how to navigate it as well as use the information contained within; or the alternative approach that is to ask the container to execute a delegate against each datum it contains, however it may be contained.

##Standard C# Containers - Low Separation
    List<int> NumList = new List<int>();
    NumList.Add(5);
    // Other additions...
    foreach(int num in NumList) {
        Console.WriteLine("Number = {0}", num);
    }

##CoolFramework Bunch Container - High Separation

    Bunch<int> Nums = new Bunch<int>();
    Nums.Add(5);
    // Other numbers added...
    Nums.EachDo( (int v) => { Console.WriteLine("Number = {0}", v); });
