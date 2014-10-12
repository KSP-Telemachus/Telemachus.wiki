0. Starting from the dev branch
1. Update version number of the Telemachus and Server projects
2. Merge to master
3. Rebuild solution
4. Tag `git tag -a v1.*.*.*` -m "version 1.*.*.*"
5. Push `git push origin master --tags`
6. Zip up the GameData folder in the publish directory.
7. Write the change log.
8. Upload to GitHub releases, KerbalStuff and Curse.
9. Update forum thread title.
10. Regenerate API-String.md using `GenerateAPIDocumentation`.
11. Push wiki.