Repro:

```
cd src/Playwright.TestingHarnessTest/test-results/nunit-should-be-able-to-forward-DEBUG-pw-api-env-var
TEST_MODE=nunit PWTEST_TEST_DIR=/workspaces/playwright-dotnet/src/Playwright.TestingHarnessTest/test-results/nunit-should-be-able-to-forward-DEBUG-pw-api-env-var dotnet test --settings=.runsettings --logger "trx;logfilename=/workspaces/playwright-dotnet/src/Playwright.TestingHarnessTest/test-results/nunit-should-be-able-to-forward-DEBUG-pw-api-env-var/result.trx" --logger "console;verbosity=detailed" --filter "nunitspectsshouldbeabletoforwardDEBUGpwapienvvar" ../..
```