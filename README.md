
*   Trusted Setting (User and Signer): In the first stage, a specific user is in
    a trusted setting with a party that we denote the signer (also known as the
    issuer). Here, trust may have been established in a variety of ways
    (authentication, log-in, etc.). To denote that the user is trusted, the
    issuer may issue a token to the user.
*   Untrusted Setting (User and Verifier): In the second stage, suppose the user
    is now in an untrusted setting with another party that we denote the
    verifier. The user is now able to prove that they were trusted by the issuer
    through the use of the prior received token. By using a cryptographically
    secure verification process, the verifier can check that the user was once
    trusted by the issuer.

At a high level, anonymous tokens provide the following privacy guarantees:

*   Unforgeability: Adversarial users are not able to fabricate tokens that will
    pass the verification step of the verifier. In particular, if a malicious
    user interacts with the signer `K` times, then the user cannot generate
    `K+1` tokens that successfully verify.
*   Unlinkability: Adversarial signers are unable to determine the interaction
    that created tokens. Suppose a signer has interacted with users `K` times
    then and receives one of the resulting signatures at random. Then, the
    signer cannot determine the interaction resulting in the challenge signature
    with probability better than random guess of `1/K`.

## Dependencies

The Private Set Membership library requires the following dependencies:

*   [Abseil](https://github.com/abseil/abseil-cpp) for C++ common libraries.

*   [Bazel](https://github.com/bazelbuild/bazel) for building the library.

*   [BoringSSL](https://github.com/google/boringssl) for underlying
    cryptographic operations.

*   [Google Test](https://github.com/google/googletest) for unit testing the
    library.

*   [Protocol Buffers](https://github.com/google/protobuf) for data
    serialization.

## How to build

In order to run this library, you need to install Bazel, if you don't have it
already. [Follow the instructions for your platform on the Bazel website. Make
sure you are installing version
8.0.1.](https://docs.bazel.build/

Note that you should have JDK 21 installed. It is needed to compile all Java
builds as currently a dependency requires this version. This build option has
been added to the 
