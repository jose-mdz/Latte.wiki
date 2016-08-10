August 10, 2016
 - 🔴 Introduction of `IRecordMeta` and `IInput` interfaces. To compile make sure all your records say they comply:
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