Contributors License Agreement
====

You agree to contribute and license your code by the terms and uses outlined by the MIT License.

**MIT License**

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Submitting a Patch or Enhancement
=====

When submitting a pull request with an enhancement or patch, please make sure the changes are isolated to the particular problem you are addressing.  Also make the changes in a separate branch and not directly against your master branch.   This makes it easier to review, and also to potentionally merge the change into the main line.

Try to keep formatting of the original files if possible.  Again this just makes it easier to review the change.

Building
====

Make sure to set the ANDROID_HOME environement variable to the location where your SDK is deployed.

The project use gradle so to build the project:

./gradlew clean assembleDebug

If you want to run tests:

./gradlew clean testDebug



Developer Resources
=====

* [[Unofficial Plex API Resources]] - A set of wiki pages and links to finding more information needed to develop clients for communicating with plex.