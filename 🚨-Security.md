Here are various security measures implemented in our application to ensure protection of user data and secure communication with the server. These measures include automatic addition of JWT tokens to HTTP requests, route guards for protecting sensitive routes, custom validation of user inputs, sanitization to prevent XSS attacks, and the use of environment files for managing API keys. Each method is explained with relevant code examples for better understanding.  

## 1. HTTP Interceptor for Automatic JWT Token Addition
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
## 2. Route Guards for Protection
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
## 3. Validators & Custom Validation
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
## 4. Custom Sanitization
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
## 5. Using Environments for API Keys
```ts
export const environment = {
  production: false,
  mapboxToken: '${{ secrets.MAPBOX_ACCESS_TOKEN }}',
  stripeToken: '${{ secrets.STRIPE_TOKEN }}',
};
```