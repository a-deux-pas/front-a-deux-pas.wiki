Here are various security measures implemented in our application to ensure protection of user data and secure communication with the server. These measures include automatic addition of JWT tokens to HTTP requests, route guards for protecting sensitive routes, custom validation of user inputs, sanitization to prevent XSS attacks, and the use of environment files for managing API keys. Each method is explained with relevant code examples for better understanding.  

## 1. Retrieval of the JWT token created by the back-end  
The security of the front-end application relies on managing JWT (JSON Web Token) tokens provided by the back-end. The token is retrieved during the login process, ensuring that only authenticated sessions can access the application's secured features.

```ts
auth(credentials: Credentials, endpoint: string): Observable<any> {
    return this.http
      .post<any>(
        `${AUTH_BASE_URL}/${endpoint}`,
        credentials,
        { responseType: 'text' as 'json' }
      )
      .pipe(
        tap((data: any) => {
          const token = data;
          // If token received, store it in local storage
          if (token) {
            localStorage.setItem('token', token);
            const userId = this.extractIdFromToken(token);
            localStorage.setItem('userId', userId);
          } else {
            // Throw error if no token received
            throw new Error('No token received');
          }
        }),
          catchError(this.handleErrorService.handleError)
      );
  }
```
## 2. HTTP Interceptor for Automatic JWT Token Addition
To secure outgoing HTTP requests, an HTTP interceptor is implemented to automatically add the JWT token to the headers of each request. This ensures that only authenticated requests are sent to the API server.  

```ts
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  constructor(private authService: AuthService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const authToken = localStorage.getItem('token');
    if (req.url.startsWith(API_URL)) {
      if (authToken) {
        const authReq = req.clone({
          setHeaders: {
            Authorization: `Bearer ${authToken}`,
          }
        });
        return next.handle(authReq).pipe(
          catchError(error => {
            if (error.status === 401) {
              this.authService.logout();
            }
            return throwError(() => error);
          })
        );
      }
    }
    return next.handle(req);
  }
}
```
## 3. Route Guards for Protection
Route guards are used to protect sensitive routes and ensure that only authenticated users can access them.
```ts
export const AuthGuard: CanActivateFn = (): Observable<boolean | UrlTree> | Promise<boolean | UrlTree> | boolean | UrlTree => {
  const authService = inject(AuthService);
  const router = inject(Router);
  const isRegistering = router.getCurrentNavigation()?.extras.queryParams?.['suite'];

  return authService.isLoggedIn().pipe(
    map(isLoggedIn => isLoggedIn || isRegistering ? true : router.createUrlTree(['/']))
  );
};
```
## 4. Validators & Custom Validation
Using custom validators ensures that user input adheres to defined rules and is verified on the client side before being sent to the server.
```ts
constructor(
  private authService: AuthService,
  private fb: FormBuilder,
  private asyncValidatorService: AsyncValidatorService,
) {
  this.loginForm = this.fb.group({
    email: ['',  { validators: [Validators.required, Validators.email] }],
    password: ['', { validators: [Validators.required] }],
    rememberMe: [true],
  }, {
    asyncValidators: this.asyncValidatorService.credentialsValidator(),
    updateOn: 'blur'
  });
}
```
## 5. Custom Sanitization
To protect against XSS attacks, a custom sanitization function is used to escape special characters in strings.
```ts
export function escapeHtml(str: string): string {
  if (!str) {
    return '';
  }
  return str.replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');
}
```