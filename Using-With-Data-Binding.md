__Step 1__ - Enable data binding in your project:
```groovy
dataBinding {
  enabled true
}
```

__Step 2__ - Declare the validation rules in XML layout:

```xml
<EditText
  android:id="@+id/name_field"
  android:layout_width="match_parent"
  android:layout_height="wrap_content"
  android:hint="@string/name"
  app:requiredValidationErrorMessage="@{@string/field_required}" />

<EditText
  android:id="@+id/nickname_field"
  android:layout_width="match_parent"
  android:layout_height="wrap_content"
  android:hint="@string/nickname"
  app:lengthValidationMin="@{3}"
  app:lengthValidationErrorMessage="@{@string/min_3_characters}" />

<EditText
  android:id="@+id/age_field"
  android:layout_width="match_parent"
  android:layout_height="wrap_content"
  android:hint="@string/age"
  app:onlyNumberValidationErrorMessage="@{@string/only_numbers}" />

<EditText
  android:id="@+id/phone_field"
  android:layout_width="match_parent"
  android:layout_height="wrap_content"
  android:hint="@string/phone"
  app:patternValidationPattern="@{PHONE_PATTERN}"
  app:patternValidationErrorMessage="@{@string/invalid_phone}" />

<EditText
  android:id="@+id/cpf_field"
  android:layout_width="match_parent"
  android:layout_height="wrap_content"
  android:hint="@string/cpf"
  android:maxLength="11"
  app:cpfValidationErrorMessage="@{@string/invalid_cpf}" />

<EditText
  android:id="@+id/email_field"
  android:layout_width="match_parent"
  android:layout_height="wrap_content"
  android:hint="@string/email"
  app:emailValidationErrorMessage="@{@string/invalid_email}" />

<EditText
  android:id="@+id/confirm_email_field"
  android:layout_width="match_parent"
  android:layout_height="wrap_content"
  android:hint="@string/confirm_email"
  app:confirmEmailValidationEmailField="@{emailField}"
  app:confirmEmailValidationErrorMessage="@{@string/emails_not_match}" />

<EditText
  android:id="@+id/password_field"
  android:layout_width="match_parent"
  android:layout_height="wrap_content"
  android:hint="@string/password"
  app:passwordValidationMinLength="@{3}"
  app:passwordValidationPattern="@{MIXED_CASE_NUMERIC}"
  app:passwordValidationErrorMessage="@{@string/invalid_password}" />

<EditText
  android:id="@+id/confirm_password_field"
  android:layout_width="match_parent"
  android:layout_height="wrap_content"
  android:hint="@string/confirm_password"
  app:confirmPasswordValidationPasswordField="@{passwordField}"
  app:confirmPasswordValidationErrorMessage="@{@string/passwords_not_match}" />
```

__Step 3__ - Declare the buttons with the validation actions in XML layout:

```xml
<Button
  android:id="@+id/validate_button"
  android:text="@string/validateFields"
  app:validationAction="@{@id/validate}" />

<Button
  android:id="@+id/clear_button"
  android:text="@string/clearValidations"
  app:validationAction="@{@id/clear}" />
```
*Note: The use of the ```app:validationAction="@{@id/clear}"``` is not mandatory.*


__Step 4__ - Map the methods to handle the validation results:

```java
@OnValidationSuccess
public void onValidationSuccess() {
    Toast.makeText("Yay!", Toast.LENGTH_LONG).show();
}

@OnValidationError
public void onValidationError() {
    Toast.makeText("Something is wrong :(", Toast.LENGTH_LONG).show();
}
```

*Note: Only the method annotated with ```@OnValidationSuccess``` is required.*

__Step 5__ - Initialize the generated class:

*Note: The generate class is localized at the same package that the source class and its name is the same name of the source class with suffix ```FieldsValidation```.*

```java

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    ActivitySampleBinding binding = DataBindingUtil.setContentView(this, R.layout.activity_sample);
    SampleActivityFieldsValidation.init(this, binding);
}
```