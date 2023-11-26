## Login
<pre>
[Fact]
public void Login_GET_ReturnsViewResult()
{
    // Act part: Call the action.
    var result = _controller.Login();

    // Assert part: Check that a view is returned.
    var viewResult = Assert.IsType<ViewResult>(result);
    Assert.Null(viewResult.ViewName); // The view name should be null if it's defaulting to the action name
    Assert.Null(viewResult.Model); // No model is expected as the action doesn't specify a model.
}
</pre>
## Result

![image](https://github.com/bxn0/ourWinch/assets/82652466/9edac31d-148b-42f0-9c26-034f82926da6)
