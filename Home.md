openZIM CMS
=========

We distribute thousands of ZIM files and dozens of update/new ones each day. *All* are created by the Zimfarm and published more or less automatically on https://download.kiwix.org. The catalog is automatically updated once a day at https://download.kiwix.org/library/library_zim.xml for the static version and at https://library.kiwix.org (OPDS) for the dymamic/API/service version (based on library_zim.xml).

This works fine but the automatic nature of the process limits us in several ways like toggling publication of a ZIM, ensuring Q&A, fine-tuning metadata or integrating with partners.

# GOAL

The Kiwix CMS is the publishing counter-part of the Zimfarm. Zimfarm allows non-tech people to manage ZIM creation ; CMS is a Web tool allowing non-tech people to handle publishing of ZIM files.

Publishing is all about managing the central catalog/library: how it is presented and where it is made available. It is **neither about creation nor distribution**.

# Concepts

A *Book* is the abstract representation of a ZIM file metadata.

The CMS core concept is the *Title*, as an entry in a Library. The *Title* describes a piece sharing a common `Name`, `Title`, `Description` metadata. One *Title* gathers different *flavors*: *with pictures*, *with videos*, *introduction only*, etc. One title gathers different revision of Books too.

A *Collection* gathers together a list of Titles. Many Collections can share a single Title.

Each ZIM file entering the CMS has to pass trough the *Quarantine* and *Staging* storage locations:
* The Quarantine is a place where the ZIM file waits to be associated to a Title. Once associated to a Title, the ZIM file is moved to Staging.
* Once in Staging, the Title *Maturity* level will drive the publishing strategy (for example `dev` meaning "no check, we want to see an output" or `robust` meaning "no reason to not publish straight to prod"). 

Each ZIM file *Book* should be attached to a *Title* and this process of matching a *Book* to a *Title* is called “reconciliation”. Reconciliation would normally happen automatically (via ZIM metadata like the `Name`). Should it fail (there are many reasons for it to), it will  be done manually. Each ZIM file (*Book*/revision) is identified by its UUID.

Each Collection provides its own *Catalog*, ie. a listing of its chosen Books (usually, most recent one per Title and Flavour).