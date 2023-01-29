# Run tests specific folder
npm test nameoffolder

# Ignore test case
test.only('pass a zero value', () => {
    expect(() => Validation.NotAllowZero(0)).toThrow();
});