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

## Logout
<pre>
[Fact]
public async Task Logout_RedirectsToLogin()
{
    // Act: Call the Logout method
    var result = await _controller.Logout();

    // Assert: Verify the SignOutAsync method was called on the SignInManager
    _signInManagerMock.Verify(s => s.SignOutAsync(), Times.Once);

    // Assert: Check that the result is a RedirectToActionResult with the correct action and controller
    var redirectToActionResult = Assert.IsType<RedirectToActionResult>(result);
    Assert.Equal("Login", redirectToActionResult.ActionName);
    Assert.Equal("Account", redirectToActionResult.ControllerName);
}
</pre>

## Result
![image](https://github.com/bxn0/ourWinch/assets/82652466/3926cb06-e84e-434f-90e4-6c07a7ee8b19)

## Register Tests
<pre>
    // This test ensures that calling the Register method returns the RegisterViewModel.
    [Fact]
    public async Task Register_ReturnsRegisterViewModel_WhenInvoked()
    {
        // Arrange
        var controller = new global::AccountController(
            userManagerMock.Object,
            signInManagerMock.Object,
            roleManagerMock.Object,
            _notyfServiceMock.Object);

        // Act: Call the Register method
        var result = await controller.Register();

        // Assert: Verify that the roles "Admin" and "Ansatt" are created.
        Assert.IsType<ViewResult>(result);
        var viewResult = result as ViewResult;
        Assert.IsType<RegisterViewModel>(viewResult.Model);
    }

    [Fact]
    public async Task Register_CreatesRoles_WhenTheyDoNotExist()
    {
        // Arrange
        roleManagerMock.Setup(x => x.RoleExistsAsync("Admin")).ReturnsAsync(false);
        roleManagerMock.Setup(x => x.RoleExistsAsync("Ansatt")).ReturnsAsync(false);
        roleManagerMock.Setup(x => x.CreateAsync(It.IsAny<IdentityRole>())).ReturnsAsync(IdentityResult.Success);

        var controller = new global::AccountController(
            userManagerMock.Object,
            signInManagerMock.Object,
            roleManagerMock.Object, _notyfServiceMock.Object);

        // Act
        await controller.Register();

        // Assert
        roleManagerMock.Verify(x => x.CreateAsync(It.Is<IdentityRole>(r => r.Name == "Admin")), Times.Once());
        roleManagerMock.Verify(x => x.CreateAsync(It.Is<IdentityRole>(r => r.Name == "Ansatt")), Times.Once());
    }


    // Helper method to create a mock UserManager.
    private static Mock<UserManager<ApplicationUser>> MockUserManager()
    {
        var userStoreMock = new Mock<IUserStore<ApplicationUser>>();
        return new Mock<UserManager<ApplicationUser>>(
            userStoreMock.Object,
            null, null, null, null, null, null, null, null);
    }
    // Helper method to create a mock SignInManager.
    private static Mock<SignInManager<ApplicationUser>> MockSignInManager(Mock<UserManager<ApplicationUser>> userManagerMock)
    {
        var contextAccessorMock = new Mock<IHttpContextAccessor>();
        var userPrincipalFactoryMock = new Mock<IUserClaimsPrincipalFactory<ApplicationUser>>();
        var signInManagerMock = new Mock<SignInManager<ApplicationUser>>(
            userManagerMock.Object,
            contextAccessorMock.Object,
            userPrincipalFactoryMock.Object,
            null, null, null, null);

        return signInManagerMock;
    }


    // Helper method to create a mock RoleManager.
    private static Mock<RoleManager<IdentityRole>> MockRoleManager()
    {
        var roleStoreMock = new Mock<IRoleStore<IdentityRole>>();
        return new Mock<RoleManager<IdentityRole>>(
            roleStoreMock.Object,
            null, null, null, null);
    }
}
</pre>
## Results
![image](https://github.com/bxn0/ourWinch/assets/82652466/73390997-5194-476e-aa9f-5a5e7ac6e572)

##RegisterView
<pre>
[Fact]
public async Task Register_Post_ValidModel_CreatesUserAndReturnsRedirect()
{

    
    _notyfServiceMock.Setup(s => s.Success(It.IsAny<string>(), It.IsAny<int?>())).Verifiable();
    // Arrange
    var model = new RegisterViewModel
    {
        // Populate the model with valid data required for registration
    };
    // Setup the UserManager to return a successful result when CreateAsync is called
    _userManagerMock.Setup(um => um.CreateAsync(It.IsAny<ApplicationUser>(), It.IsAny<string>()))
        .ReturnsAsync(IdentityResult.Success);

    // Instantiate the controller with the mocked dependencies
    var controller = new AccountController(_userManagerMock.Object, _signInManagerMock.Object, _roleManagerMock.Object,_notyfServiceMock.Object);

    // Act
    var result = await controller.Register(model);

    // Assert
    // The result should be a redirect to the Dashboard's Index action
    result.Should().BeOfType<RedirectToActionResult>();
    var redirectToActionResult = result as RedirectToActionResult;
    _notyfServiceMock.Setup(s => s.Success(It.IsAny<string>(), It.IsAny<int?>())).Verifiable();

    redirectToActionResult.ControllerName.Should().Be("Dashboard");
    redirectToActionResult.ActionName.Should().Be("Index");
    // Verify that CreateUser was called once
    _userManagerMock.Verify(um => um.CreateAsync(It.IsAny<ApplicationUser>(), It.IsAny<string>()), Times.Once);
}

// More tests go here, following the same structure as the one above

// Helper method to create a mock UserManager
private static Mock<UserManager<ApplicationUser>> MockUserManager()
{
    var userStoreMock = new Mock<IUserStore<ApplicationUser>>();
    return new Mock<UserManager<ApplicationUser>>(
        userStoreMock.Object, null, null, null, null, null, null, null, null);
}

// Helper method to create a mock SignInManager
private static Mock<SignInManager<ApplicationUser>> MockSignInManager()
{
    var contextAccessorMock = new Mock<IHttpContextAccessor>();
    var userPrincipalFactoryMock = new Mock<IUserClaimsPrincipalFactory<ApplicationUser>>();
    return new Mock<SignInManager<ApplicationUser>>();

}

// Helper method to create a mock RoleManager
private static Mock<RoleManager<IdentityRole>> MockRoleManager()
{
    var roleStore = new Mock<IRoleStore<IdentityRole>>();
    return new Mock<RoleManager<IdentityRole>>(
        roleStore.Object, null, null, null, null);
}
</pre>

## Results
![image](https://github.com/bxn0/ourWinch/assets/82652466/b230aac6-5b96-441b-8e2b-514bdbd9de7c)

