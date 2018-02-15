This wiki represents the Convalida docs.

## Introduction

### Motivation

The main motivation is to facilitate __writing__ and __maintenance__ of Android applications.

In addition, another goal is to increase the developers productivity in Android applications development.

__Robert C. Martin__ wrote in "Clean Code: A Handbook of Agile Software Craftsmanship":

> *The ratio of time spent reading [code] versus writing is well over 10 to 1. [...] Of course there’s no way to write code without reading it, so making it easy to read actually makes it easier to write.*

### How?

Using __Java annotations__, developers can define which the validation rule will be applied to the fields, and let Convalida generates the fields validation code at __compile time__.

## Current supported validations

* __Required Fields__
* __E-mail Fields__
* __Confirm E-mail Fields__
* __Min/Max Fields__
* __Only Number Fields__
* __Regex Fields__
* __Password Fields__
* __Confirm Password Fields__

## Code sample

Is your Android field validation code __easy to write, read, and maintain__?

Look at that:

```java
public class SampleActivity extends Activity {

    @NotEmptyValidation(R.string.field_required)
    EditText nameField;

    @OnlyNumberValidation(R.string.only_numbers)
    EditText ageField;

    @EmailValidation(R.string.invalid_email)
    EditText emailField;

    @ConfirmEmailValidation(R.string.emails_not_match)
    EditText confirmEmailField;

    @PasswordValidation(min = 3, errorMessage = R.string.invalid_password)
    EditText passwordField;

    @ConfirmPasswordValidation(R.string.passwords_not_match)
    EditText confirmPasswordField;

    @ValidateOnClick
    Button validateButton;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_sample);
        SampleActivityFieldsValidation.init(this);
    }

    @OnValidationSuccess
    public void onValidationSuccess() {
        Toast.makeText("Yay!", Toast.LENGTH_LONG).show();
    }

    // [...]

}
```

