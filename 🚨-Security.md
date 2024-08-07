Here is an overview of the security measures implemented in our application to protect user data and ensure secure communication with the server.

## 1. Authentication Token management  
We use authentication tokens to manage user sessions. The token is retrieved during the login process and securely stored to enable access to protected features.

```ts
auth(credentials: Credentials, endpoint: string): Observable<any> {
  return this.http.post<any>(`${AUTH_BASE_URL}/${endpoint}`, credentials)
    .pipe(
      tap((response: any) => {
        const token = response?.token;
        if (token) {
          // Securely store the token for future requests
          localStorage.setItem('authToken', token);
        } else {
          throw new Error('Failed to retrieve token');
        }
      }),
      catchError(error => this.handleErrorService.handleError(error))
    );
}
```
## 2. Automatic Token addition to requests
We employ a mechanism to automatically add the authentication token to outgoing request headers, ensuring secure communication with the server. 

```ts
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  constructor(private authService: AuthService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const authToken = localStorage.getItem('authToken');
    const authReq = authToken ? req.clone({
      setHeaders: {
        Authorization: `Bearer ${authToken}`
      }
    }) : req;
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
```
## 3. Route protection
Sensitive routes are protected using guards to ensure that only authenticated users can access them.

```ts
export const AuthGuard: CanActivateFn = (): Observable<boolean | UrlTree> | Promise<boolean | UrlTree> | boolean | UrlTree => {
  const authService = inject(AuthService);
  const router = inject(Router);
  return authService.isLoggedIn().pipe(
    map(isLoggedIn => isLoggedIn ? true : router.createUrlTree(['/login']))
  );
};
```
## 4. User input validation
We use validators to ensure that user input adheres to defined rules before being sent to the server.

```ts
constructor(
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
## 5. Data sanitization
To prevent XSS attacks, we use sanitization functions to escape special characters in strings.

```ts
export function escapeHtml(str: string): string {
  return str.replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');
}
```