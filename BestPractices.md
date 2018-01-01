## List your best practices to use ngrx better!
> If you want to contribute to this part, please follow the same structure: a link to your section + your section body + sign with your pseudo + end by horizontal line.

## Summary

[Improve import syntax](#improve-import-syntax)

***

### Improve import syntax
Maybe you're tired to import your files like this:<br>
`import {Something} from '../../../path/to/something';`

You can find [an interesting article](https://medium.com/@tomastrajan/6-best-practices-pro-tips-for-angular-cli-better-developer-experience-7b328bc9db81) about best practices for your Angular app. For a convenient import syntax, just add the following in your `tsconfig.json`:
```
"paths": {
   "@app/*": ["app/*"],
   "@env/*": ["environments/*"]
}
```
So, you just need to import your files like this:<br>
`import { SomeService } from "@app/core"`
***

