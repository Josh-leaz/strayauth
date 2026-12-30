# Similar projects

These projects were read from source on 2026-12-23, unless a row says otherwise. They solve different problems, and
you may want them as well.

| Project | What it does | Compared with strayauth |
| --- | --- | --- |
| [soroban-authscope](https://github.com/mxrtins04/soroban-authscope) | Checks authorization entries against a policy file, offline. | Tells you whether an entry is allowed by your rules. It does not execute anything, and says so. |
| [soroauth-explain](https://github.com/soroauth/soroauth-explain) | Explains in words what an entry permits. | Meant for the person about to sign. It does not execute anything. |
| [sorohunter](https://github.com/Galmanus/sorohunter) | Runs contract WASM against several classes of authorization fault. | The closest. It covers faults that strayauth does not, such as missing checks, `__check_auth` mistakes and too-narrow `require_auth_for_args`. It does not take a recorded entry out of a call and submit it alone. |
| [Breakwater](https://github.com/Belvast-Innovation/Breakwater) | Runs random sequences of calls against invariants that you declare. | Finds faults that need several calls, which strayauth does not look for. It calls your functions as a whole and does not submit part of an authorization alone. Read on 2026-12-24, from its README and its code for authorization. |
| `mock_all_auths` in soroban-sdk | Refuses a call that has a stray entry. | The first line of defence, and free. It says that the call has one, not whether it can be used or what is lost. A test can turn it off with `mock_all_auths_allowing_non_root_auth`. |

If we describe your project wrongly, please say so in [Q&A](https://github.com/standing-order-labs/strayauth/discussions/categories/q-a).
