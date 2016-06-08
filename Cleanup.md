Much of the code in OpenRW is not up to par, it is either poorly designed or brittle. These are the issues that should be fixed over time to improve the code quality.

**ifstream Usage**
- [ ] Fix all text-mode usages
- [ ] _long term_: determine how to handle packaged & unpackaged files

**TXD/DFF Loading**
- [ ] Properly store Texture Dictionary structure
- [ ] Uncouple DFF and TXD loading from OpenGL