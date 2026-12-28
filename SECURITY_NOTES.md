# Historical movie sample configuration

The movie recommendation sample contained a provider key in JavaScript and notebooks. Those values have been removed.

The browser integration is disabled until a server-side proxy is implemented. Notebook preprocessing reads `TMDB_API_KEY` from the local environment. Do not commit that variable or notebook outputs containing authenticated request URLs.

The original provider key should be rotated by its owner. Removal from the current tree does not revoke it or remove historical copies. The audit did not call the provider or test key validity.
