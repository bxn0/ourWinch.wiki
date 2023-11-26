## Login
<pre>
`[Fact]`
`public void Login_GET_ReturnsViewResult()`
`{`
    `// Act part: Call the action.`
    `var result = _controller.Login();`

    `// Assert part: Check that a view is returned.`
    `var viewResult = Assert.IsType<ViewResult>(result);`
    `Assert.Null(viewResult.ViewName); // The view name should be null if it's defaulting to the action name`
    `Assert.Null(viewResult.Model); // No model is expected as the action doesn't specify a model.`
`}`
`</pre>`
## Result

![image](https://github.com/bxn0/ourWinch/assets/82652466/9edac31d-148b-42f0-9c26-034f82926da6)

## LoginView
<pre>
 [Fact]
 public async Task Login_ValidModel_RedirectsToDashboardIndex()
 {
     // Arrange
     var model = new LoginViewModel
     {
         Mobilno = "94719352",
         Password = "Icardi1990!",
         RememberMe = false
     };

     // Setup the SignInManager to return a successful result when a password sign-in is attempted
     _signInManagerMock.Setup(x => x.PasswordSignInAsync(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>()))
         .ReturnsAsync(Microsoft.AspNetCore.Identity.SignInResult.Success);

     _controller.ControllerContext.HttpContext = new DefaultHttpContext();
     _controller.TempData = new TempDataDictionary(_controller.ControllerContext.HttpContext, Mock.Of<ITempDataProvider>());
     // Act
     var result = await _controller.Login(model);

     // Assert
     // Verify that the result is a RedirectToActionResult with the correct action and controller names
     var redirectToActionResult = Assert.IsType<RedirectToActionResult>(result);
     Assert.Equal("Index", redirectToActionResult.ActionName);
     Assert.Equal("Dashboard", redirectToActionResult.ControllerName);
 }
</pre>
## Result
![image](https://github.com/bxn0/ourWinch/assets/82652466/771e9f41-bd25-444a-b904-c3aba2618930)
