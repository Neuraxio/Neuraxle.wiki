1. Ensure tests and status checks all pass in the [master](https://github.com/Neuraxio/Neuraxle).
2. Increment version number [here](https://github.com/Neuraxio/Neuraxle/blob/master/neuraxle/__init__.py) so as to fit the next according [milestone](https://github.com/Neuraxio/Neuraxle/milestones). Ensure the milestone is complete.
3. Add a git tag
4. Remove the `iframe` and the sponsors' logo images in the README (because this will crash upon uploading to PyPI: HTML is not supported). 
5. Upload to PyPI.
6. Don't forget to push the git tag. Don't push the temporary removals that were done in the README.
7. Ensure the new version number on [PyPI](https://pypi.org/project/neuraxle/) fits the uploaded one. Enjoy!