### What is Dredd ? 
Dredd is a language-agnostic command-line tool for validating API description document against backend implementation of the API. Dredd reads your API description and step by step validates whether your API implementation replies with responses as they are described in the documentation. Dredd is available as a npm package.

### How it works ?

- It takes your API description document,
- creates expectations based on requests and responses documented in the document,
- makes requests to tested API,
- checks whether API responses match the documented responses,
- reports the results.

Please check out the entire flow [here](http://dredd.readthedocs.io/en/latest/how-it-works/).

What Dredd does out of the box is make requests to the api and validate the response to the one written in the docs. But for populating database for each request, we require to executing some code before and after each request. For this Dredd provides an Api which can be then accessed by the language specific hooks.  Hooks are code blocks executed in defined stage of execution lifecycle. In the hooks code you have an access to compiled HTTP transaction object which you can modify.

### It is not a replacement to unit tests: 

Please remember that dredd is essentially a testing framework to make sure that the docs are correct according to the API. But as we're implementing flask-rest-jsonapi which handles the data modifications out of the box, we will be testing whether the API does those functions as expected or not. 

But remember that Dredd is not a alternative for unit testing. **Each of the validation functions, permission decorators and helpers should have their own set of unit tests**. Testing of the aforementioned entities should not be done in Dredd in any case. Isolated testing of all entities is necessary.

The configuration of dredd is stored in a dredd.yml, please have a look in the official docs for more. The awesome [Apiary test reporter](https://help.apiary.io/tools/automated-testing/testing-reporter/) makes it really easy to analyze the errors.

### Setting up dredd locally 

- Please set up a fresh db and add its url to the `.env` file
  `TEST_DATABASE_URL=postgresql://open_event_user:start@127.0.0.1:5432/opev_test`
- Change app config in the .env
  `APP_CONFIG=config.TestingConfig`
- You can setup up a script file which runs the tests without editing the .env for APP_CONFIG like following: 
  ```bash
  export APP_CONFIG=config.TestingConfig
  dredd
  ```

### Documentation:
- [Dredd docs](http://dredd.readthedocs.io/en/latest/)

- [Dredd github repo](github.com/apiaryio/dredd)

- [Dredd hooks python docs](http://dredd.readthedocs.io/en/latest/hooks-python/)

- [Dredd hooks python github repo](github.com/apiaryio/dredd-hooks-python)