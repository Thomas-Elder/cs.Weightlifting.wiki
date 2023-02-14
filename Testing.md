Unit tests for the API are written using XUnit and NSubstitute for mocking. In Visual Studio these tests are discovered automatically and can be run anytime. 

Using a Github workflow these tests are also run automatically on commit to the master branch when pushed to Github. The specification of this workflow is under Actions, in the API.yml file.