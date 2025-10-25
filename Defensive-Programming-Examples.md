# Email Validation

## Description:
Validates that a user enters a properly formatted email address before allowing sign-in or registration. Prevents malformed or empty email inputs from causing authentication errors.

[Code](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/690ad6ab4eb739149763a9330294f79f38c7e66b/Capture/src/utils/validation.js#L1-L7)

# Password Complexity Validation

## Description:
Ensures that passwords include at least one uppercase letter, one lowercase letter, one number, and one special character, reducing the risk of weak passwords.

[Code](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/690ad6ab4eb739149763a9330294f79f38c7e66b/Capture/src/utils/validation.js#L9-L22)

# Username Validation

## Description:
Enforces a 3–15 character username format that allows only letters, numbers, and underscores. This prevents issues with special characters or excessively long usernames.

[Code](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/690ad6ab4eb739149763a9330294f79f38c7e66b/Capture/src/utils/validation.js#L24-L38)


# Confirm Password Validation

## Description:
Verifies that the confirmation password matches the original password, preventing user mistakes during registration.

[Code](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/690ad6ab4eb739149763a9330294f79f38c7e66b/Capture/src/utils/validation.js#L40-L46)

# Sign-In Password Validation

## Description:
Before allowing navigation to the Home screen, the app validates that the password fields are properly filled. This prevents attempts to authenticate with empty or malformed input.

[Code](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/690ad6ab4eb739149763a9330294f79f38c7e66b/Capture/src/utils/validation.js#L48-L54)