# Release Process

Once we have merged a set of feature branches into the `develop` branch and are ready to cut a release:
```
git hf release start X.Y.Z
# Edit build.sbt so that version == X.Y.Z
git hf release finish X.Y.Z
git clean ghpagesPushSite
git publishSigned sonatypeRelease
```

Code should now be available from Maven Central at version X.Y.Z.