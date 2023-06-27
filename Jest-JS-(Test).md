# Run tests specific folder
npm test nameoffile
npm test BusinessValuation.test.js

# Ignore test case
test.only('pass a zero value', () => {
    expect(() => Validation.NotAllowZero(0)).toThrow();
});