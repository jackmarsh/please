go_test(
    name = "sandbox_test",
    srcs = ["sandbox_test.go"],
    data = {
        "please_sandbox": "//tools/sandbox:please_sandbox",
    },
    labels = [
        # Needs privileges the docker executor CI jobs cannot grant.
        # These tests run "manually" on machine executors in .circleci/config.yml
        "manual",
    ],
    sandbox = False,
    deps = [
        "///third_party/go/github.com_stretchr_testify//require",
    ],
)
