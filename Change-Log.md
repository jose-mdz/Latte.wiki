August 10, 2016

🔴 **You will get compile errors**. Introduction of `IRecordMeta` and `IInput` interfaces. 

Before compiling make sure all your records say they comply with the new interface:
```typescript
// Before
getMetadata(){
  // Return your meta
}

// Now
getMetadata(): IRecordMeta{
  // Return your meta just as before
}
```

July 20, 2016

🔴 **You will get behavior errors**. Introduction of `ISave` and mechanics of saving in `View` class were greatly changed.
Check the API for reference of how saving works



🔵 Other Changes: [todo]