[AuthenticationService]^-[MultipleTypeAuthenticationService]
[MultipleTypeAuthenticationService]uses-.->[AuthenticationSpi]
[AuthenticationSpi]^-[PasswordAuthentication]
[AuthenticationSpi]^-[TokenAuthentication]
