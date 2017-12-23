Section that explain the different architectures

# The main architecture
The first time you launch the generator, 3 main files are created:

* **all-effects.ts** - Contains all the imports of @ngrx/effects and export an array of these to easily provide them in the EffectModule.
* **app.store.ts** - Contains the interface State for the typing, the imported reducers to provide to the StoreModule of @ngrx/store + the custom meta-reducers.
* **StoreReduxor.module.ts** - Module wrapper importing and configuring @ngrx

