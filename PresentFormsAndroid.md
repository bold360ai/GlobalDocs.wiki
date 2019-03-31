> This article will help you to present your own implementations to chat forms.

## Forms

Supported forms are: preChat, postChat, unavailable. 
### Using custom forms
In order to change SDK provided implementation, or add implementations that are not available .  
1. Implement the `FormProvider` interface.    
When a form should be displayed, the `presentForm` method will be called. 
   ```kotlin
   interface FormProvider {
       fun presentForm(formData: FormData, callback: FormListener)
   }
   ```  
  * `FormData` - contains all the data needed to present the form: fields, branding map, etc...
  * `FormListener` - The form completion block 
    ```kotlin
    interface FormListener : Completion<Form?> {
        fun onCancel(@FormType formType: String?)
    }
    ```
    - `onComplete` will be called when the form is submitted.    
      As parameter we pass the form to submit, which should contain the user inputs.
      ```kotlin
      formListener.onComplete(formData.form)
      ```
      > **_NOTE:_** If called with `null` value, indicates there is no implementation for the form, and the    
      SDK should display its default form, if available.   
  
    - `onCancel` should be called if the form submission was canceled.
      ```kotlin
      formListener.onCancel(formType) //One of the following constants: PreChatForm / PostChatForm / UnavailabilityForm
      ```
  
2. Pass implementation on `ChatController` build. 
   ```kotlin
   //passing FormProvider 
   ChatController.Builder(getContext()).formProvider(FormProviderImpl)...build(...)
   ```

  


---
## Implementation example

### Form Implementation

```kotlin
interface FormPresenter {
    fun build()
    fun submit()
}

class PreChatFormDummy: Fragment(), FormPresenter {

    private var data: FormData? = null
    private var isSubmitted = false
    private var listener: WeakReference<FormListener>? = null

    companion object {
        @JvmStatic fun create(data: FormData, listener: FormListener) : Fragment {
            return FormDummy().apply {
                this.data = data
                this.listener = listener.weakRef()
            }
        }
    }

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
    return inflater.inflate(R.layout.prechat_layout, container, false)
}

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        build()
    }

    override fun build() {
        .....
        update the formData.form with form field listeners
    }

    override fun submit() {
        isSubmitted = true
        listener?.get()?.onComplete(data?.chatForm)
        fragmentManager?.popBackStack()
    }

     override fun onStop() {

        if (!isSubmitted) {
            listener?.get()?.onCancel(data?.formType)
        }

        super.onStop()
    }
}
```

#### The `FormProvider` interface Implementation

```java
    @Override
    public void presentForm(@Nullable FormData formData, @Nullable FormListener formListener) {

        // Demo implementation - present a dummy form :

         if (formData != null) {
            Fragment fragment = null;
            if (formData instanceof PreChatData) {
                fragment = FormDummy.create(formData, callback)
            } else if (formData instanceof PostChatData) {
                .....
            }

            getFragmentManager()
                    .beginTransaction()
                    .add(R.id.content_main, fragment)
                    .addToBackStack(null)
                    .commit();
        }

    }
```

### How to skip Prechat Form

In order to skip the prechat, add the following implementation:

```Java
BoldAccount boldAccount = new BoldAccount(bold api key)
boldAccount.skipPrechat();
```

#### Adding Department as extra data

While skippping the prechat, the department is the agent's default department.
In order to set another deparment, add the following at the BoldAccount creation:

```Java
boldAccount.addExtraData(new Pair<>(VisitorDataKeys.Department, bold department code));
```