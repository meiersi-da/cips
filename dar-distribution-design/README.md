# App upgrades and DAR distribution: design previews

**This is not meant to become a CIP.**
It is a focal point for aligning the work on app upgrades and DAR distribution across the ecosystem.
We share it as a pull request to this repository because that is currently the best place to do so: the related proposals are discussed here, and every line can be commented on.

Rolling out or upgrading a Daml app on Canton Network requires every validator operator that hosts an involved party to obtain, review, upload and vet the app's .dar files.
Several CIPs and Development Fund proposals address parts of this problem.
Digital Asset is working on a design for the whole. Two previews of it are mirrored here:

- [Canton-native apps](canton-native-apps.md) (working title): who decides which code runs for an app, and how that code reaches validator nodes.
- [Better mixed-version support for SCU](mixed-version-scu.md): how transactions keep working while parties vet different versions of a package.

Both are work in progress and very likely to change. Each section states its status.
The terms shared by this page and the two previews are explained in [Terminology](#terminology) at the end.

## Pieces of the problem

| Piece | Today | Direction of the designs | Preview |
|---|---|---|---|
| A. Publish packages, provenance and audits | ad hoc per app provider | the app provider publishes the packages of its app | Canton-native apps |
| B. Discover and deliver .dar files | uploaded by each node operator | nodes download them on demand | Canton-native apps |
| C. Decide who vets what | the node operator, per participant | the party, per app; secure auto-upgrades | Canton-native apps |
| D. Plan and apply vetting changes | scripts per operator | driven by what the app provider publishes | Canton-native apps |
| E. Transact during a roll-out | one version per package name in a transaction | a version per transaction node | Mixed-version support |
| F. Isolate apps from each other | none: one vetting state per participant for all apps; authority delegated in one app can be used on another | a vetting state per app; restricted cross-app calls | Canton-native apps |

## Challenges

We aim for a holistic solution on MainNet in 2027.
It needs changes to the Canton protocol and the Daml engine, and a migration of the apps that are live.
Intermediate solutions are therefore needed, and several are being built or proposed.

- **The path.** We have not worked out which intermediate solutions to build, and how apps, users, wallets and validator operators move from them to the holistic solution without doing the work twice.
- **Coherence.** The pieces must fit together into one consistent solution. Several tools for the same job are prone to confuse app providers, users and operators about which one to use, and each of them has to be supported and migrated.

Working on both together is a main reason for sharing these previews early. Input from the teams working on the proposals below is especially welcome.

## Related work

Brief, non-authoritative summaries as of 2026-12-14, limited to what each proposal says about the pieces above; the proposals themselves are the reference. Corrections and additions are welcome.
`cips#n` is a pull request in [canton-foundation/cips](https://github.com/canton-foundation/cips/pulls), `dev-fund#n` one in [canton-foundation/canton-dev-fund](https://github.com/canton-foundation/canton-dev-fund/pulls).

| Proposal | Summary | Pieces |
|---|---|---|
| [cips#168](https://github.com/canton-foundation/cips/pull/168) Standard Package Validation and Distribution (draft) | App providers publish signed package metadata and per-network target vetting states in Git, optionally OCI; auditors publish signed attestations. Validator node providers verify them and compute their vet and unvet requests. | A, B, C, D |
| [cips#305](https://github.com/canton-foundation/cips/pull/305) Token Package Discovery (draft) | Instrument admins publish the package ids of their token and a .dar URL template as credential claims. Clients download the .dar files and recompute the package ids; vetting stays with the node operator. | A, B |
| [cips#277](https://github.com/canton-foundation/cips/pull/277) Token Data Disclosure Standard (draft) | Mostly about public token data. Its package part: admins list a token's packages with their status at a public URL and serve one .dar per package. | A, B |
| [Obsidian: Package Distribution](https://github.com/canton-foundation/canton-dev-fund/blob/main/proposals/2026-07-Obsidian-Package-Distribution.md) (approved, dev-fund#533) | Package registry: keys repository for publishers and auditors, OCI registry, and a `dpm` plugin that resolves and hash-pins .dar files and checks audit attestations. Also source-to-.dar verification and a discovery site. | A, B |
| [PixelPlex and DA: App Metadata and Deployment Standardization](https://github.com/canton-foundation/canton-dev-fund/blob/main/proposals/2026-07-Pixelplex-DA-Canton_Application_Metadata_And_Deployment_Standardization.md) (approved, dev-fund#606) | Finalizes cips#168. Builds an operator CLI that decompiles Daml-LF to readable Daml, checks dependencies against a participant, and plans and applies upload and vetting per participant after approval. | A, D |
| [LYNC: Daml Deployment Toolkit](https://github.com/canton-foundation/canton-dev-fund/blob/main/proposals/2026-05-LYNC-daml_deployment_toolkit.md) (approved, dev-fund#322) | `dpm canton-deploy`: builds and uploads .dar files, optionally vets them, allocates parties and runs scripts, from one configuration per network. | D |
| [Moonsong Labs: Git-Based DAR Dependencies](https://github.com/canton-foundation/canton-dev-fund/blob/main/proposals/2026-03-Moonsong-Labs-canton-git-based-dependencies.md) (approved, dev-fund#105) | `dpm` fetches prebuilt .dar files referenced from Git repositories, pinned to commit SHAs, for use as build dependencies. Delivers .dar files to builds, not to nodes. | B |
| [dev-fund#401](https://github.com/canton-foundation/canton-dev-fund/pull/401) Daml Package Registry (open) | Registry of Daml source packages for `dpm`: publish, resolve, fetch and build, with checksummed lock files. Library reuse at build time; no .dar delivery to nodes or vetting. | A |
| [dev-fund#91](https://github.com/canton-foundation/canton-dev-fund/pull/91) Party-Aware Daml Upgrade and Vetting Planner (open) | Read-only CLI that snapshots a participant's packages, vetting state and active contracts, analyses new .dar files, and emits an ordered plan to upload, vet, unvet and roll back. | D |
| [dev-fund#746](https://github.com/canton-foundation/canton-dev-fund/pull/746) DAR Relay (open) | Service run by each validator provider: developers submit .dar files, operators approve, and it uploads and vets them on the provider's nodes hosting a party. Forwards requests to co-hosting providers, who approve separately. | B, C, D |
| [dev-fund#1061](https://github.com/canton-foundation/canton-dev-fund/pull/1061) `dpm canton-upgrade` (open) | `dpm` commands for a version upgrade: validate a .dar, report which counterparties vet the new version, pin package ids, migrate contracts, and unvet the old version once no contracts use it. | D, E |
| [dev-fund#1116](https://github.com/canton-foundation/canton-dev-fund/pull/1116) Token Package Discovery (open) | Takes cips#305 through review and builds a publisher tool, a client library and a conformance checker for it. | A, B |

## Commenting

Comment on the lines of this pull request, in any of the three files.
The two previews are mirrors of working copies and are refreshed in separate commits; comments on changed lines then show as outdated.
To refer to the text from elsewhere, link to a commit of this pull request.

## Terminology

How to read the terms shared by this page and the two previews. Terms that only one preview uses are defined there.

**Nodes**

- **Validator node, participant:** the same thing; the previews use both names. A participant *hosts* parties.
  In Mixed-version support, *validator* also names a participant in its role of re-running a transaction to confirm it.
- **Node operator, validator operator:** whoever runs a validator node. cips#168 calls this role the validator node provider.
- **Confirming nodes of a party:** the participants that host the party and confirm transactions on its behalf.

**Packages**

- **.dar file, DAR:** an archive of Daml packages. It is the unit that is distributed; vetting and transactions refer to packages.
- **Package id, package name, version:** a package id is the hash of a package. Packages with the same package name are versions of each other.
  In Mixed-version support, *version* always means one such package id.
- **Upgrade:** of a package, a newer version under the same package name that is compatible under smart contract upgrades (SCU).
  Of an app, a change to the set of packages used for the app's contracts.
- **Roll-out:** the period in which only some parties vet the new version. *Mixed-version* refers to transactions in that period.

**Vetting**

- **Vet, unvet:** to declare, in the topology state, that a package is accepted, or no longer accepted, for validating transactions.
  Canton-native apps also says *whitelist* for this.
- **Vetting state:** the set of vetted packages. Today a participant has one per synchronizer, and a party's vetting state is what all its hosting participants vet.
  With Canton-native apps, a party has one per app that it installed.
  Mixed-version support only depends on the vetting state of parties, so it reads the same under both.
- **Target vetting state, target state:** the set of packages that an app provider wants the parties using its app to vet.
- **Package selection:** the submitting participant's choice of versions for a transaction, given the vetting states of the parties involved. TAPS (topology-aware package selection) is today's algorithm.

**Transactions**

- **Node:** an action in a transaction: a create, exercise or fetch, with its package.
- **Informees, witnesses of a node:** as in the ledger model. The informees are the parties entitled to see the node itself. The witnesses also include the informees of its ancestors, as they see the node as part of a larger action.

**Apps**

- **App:** informally, the Daml packages and services that an organization offers. Canton-native apps makes it precise: the contracts annotated with the same app provider.
- **App provider:** the party that identifies an app; also the organization behind it.
- **User:** a party that uses an app; also the person or organization that controls the party.
- **App install, app manifest:** the topology state proposed by Canton-native apps. The manifest is what an app provider publishes about its app; an install is a party's decision to use an app.
- **Auto-upgrade:** a party accepts changes to an app's target vetting state without deciding on each.
- **Cross-app call:** an action on a contract of one app as a consequence of an action on a contract of another.
