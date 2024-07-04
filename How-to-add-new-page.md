# About
Acquisition app supports hash routing to switch beetwen the pages. We are able to do that by installing HashRouter component https://reactrouter.com/en/main/router-components/hash-router. Thanks to hash router after refreshing the page we ares still on the same page and we are not returend to default.

# How to add new page to router?
To add new page we need to define the url to page in file vnav_acquisition/front_app/src/paths.ts. After doing so you can add a new page. 
In HashRouter in Routes Component add new Route commponent and specify path from paths file like this
<br/>
``
path={routes.YourPage}
``
<br/>
After that you can specify what Component will be shown after loading this url. 
<br/>
``
element={<YourComponent/>}
``

## Good to Know
Firstly if component is fetching data it is a good practcie to Suspend him and show loader. You can do it by adding Suspense Component. Secondly 
if you want a full secure website you should also use a ErrorBoundary Component. Thanks to that if the fetch would fail the page will show ErrorComponent specified in ErrorBoundary. 
Full example below.

```jsx
<HashRouter>
  <Routes>
    <Route
      path={routes.Home}
      element={
        <Container maxWidth="lg" style={{ marginTop: '20px' }}>
        {config === null ? (
          <LoadingBar/>
        ) : (
          <ErrorBoundary fallback={<Error config={'config'}/>}>
            <Suspense fallback={<LoadingBar/>}>
              <ConfigChange
              config={config}
              setConfig={setConfig}
              handleReset={handleReset}
            />
            </Suspense>
          </ErrorBoundary>
        )}
  </Routes>
</HashRouter>
```