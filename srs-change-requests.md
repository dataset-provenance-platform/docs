# SRS change requests

Points where the implementation needed a decision that SRS v1.1 leaves open or states differently.
The SRS itself is unchanged. The team should accept or reject each point; accepted ones go into the
next SRS version.

## Interfaces

| # | SRS | What was built | Why |
|---|---|---|---|
| 1 | CI-1: the browser sends a bearer token | The browser uses an `HttpOnly` cookie and a CSRF token. Other API clients use the bearer token. Both use the same server-side session | Scripts in a page cannot read an `HttpOnly` cookie, so a stolen token is less likely |
| 2 | Table 3.5: node agent endpoints | Added: cancel a job, download the finished model | FR-083b and FR-103a need them |
| 3 | Table 3.5 and CI-5: aggregation server | Added: cancel a job, download the finished model | Same reason |
| 4 | Table 3.5: `GET /health`, `GET /datasets` | Health also returns the node's own ID, and the dataset list also returns a file hash | The ID binds each job token to one node; the hash supports duplicate detection |
| 5 | FR-105 to FR-107 name no interface | A separate evaluation service trains the baseline and scores both models | The backend stays free of PyTorch, and the test set never reaches the nodes |
| 6 | SI-4: Flower server and client API | `start_server` and `start_client` of Flower 1.47, which Flower marks as deprecated | Flower's newer runtime sends program code to the nodes, which DC-7 and FR-079a forbid. The version is pinned and used in two files only |

## Behaviour

| # | SRS | What was built | Why |
|---|---|---|---|
| 7 | NFR-AVL-003: records survive a restart of the local chain | The chain's start script keeps a journal of all transactions and replays it | Hardhat's local network forgets everything when it stops |
| 8 | FR-025: a new version | The new version becomes current when the chain confirms it. Until then, researchers see the previous one and the dataset cannot be edited again | Avoids showing a version that has no blockchain record |
| 9 | FR-026: nothing is saved when the fingerprint and the license reference are unchanged | The license counts as unchanged when the template version and the additional conditions are the same | The attribution statement names the dataset version (FR-048b), so the license reference would change with every edit |
| 10 | FR-046, FR-047: template versions | An earlier version stays Active until an Administrator retires it | The SRS does not say that a new version retires the old one |
| 11 | FR-005: locked accounts | Locking stops new sign-ins. A session that is already open continues | Otherwise anyone could sign another user out by entering wrong passwords |
| 12 | FR-054: one open request for each dataset | One request has one training mode, so a researcher who wants both modes needs two requests, one after the other | Follows from FR-054 and FR-077b together |
| 13 | Table 3.34: a client that fails the FR-087 checks is excluded | A node that cannot be reached at the start is excluded in the same way, as long as three nodes remain | The table does not mention this case |
| 14 | FR-011: pseudonyms | Administrators have the prefix `ADM` | They also appear in the audit log |

## Screens and messages

| # | SRS | What was built | Why |
|---|---|---|---|
| 15 | Table 3.2: screens | Added: a public first page, blockchain records, evaluation, and settings | FR-075, FR-105 to 107 and FR-115 need a screen |
| 16 | Use case 3.3.1 A1: account recovery | The sign-in page says to contact an Administrator | No requirement describes a recovery process |
| 17 | Use case 3.3.5 A5: the owner is told about a withdrawn request | This notification is sent | Table 3.38 does not list it |
| 20 | FR-105: size of the baseline's training data | The baseline trains on as many examples as the federated job, taken from the approved central dataset with the same label shares | Use case 3.3.11 asks for a like-for-like comparison. More central data would favour the baseline |

## To confirm with the advisor

| # | SRS | Question |
|---|---|---|
| 18 | DC-10: permitted datasets | The experiment uses the Amharic part of MasakhaNEWS. Its Hugging Face page names the AFL-3.0 license, but we did not find a license file in its GitHub repository. Is this use permitted? Generated data is ready as a replacement |
| 19 | DC-12: licenses of components | The fonts use the SIL Open Font License, and one test tool (`@axe-core/playwright`) uses MPL 2.0. Both permit academic use, but DC-12 does not list them |
