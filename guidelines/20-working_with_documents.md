> [!WARNING]
> **⚠️ ARCHIVED:** This repository is no longer maintained. The project has moved to [smals-belgium/shared-myhealth](https://github.com/smals-belgium/shared-myhealth/tree/main/packages/web-component-integration).
> The up-to-date version of this page is at: https://github.com/smals-belgium/shared-myhealth/blob/main/packages/web-component-integration/guidelines/20-working_with_documents.md

# Guideline on working with documents

This guideline describes how a web component should handle documents from a functional point of view.
For the technical details of the event payloads (`title`, `content`, `mimeType`, `url`, `audience`, ...),
see [03 - Component events](./03-component_events.md).

## General principles

* Document events are fire-and-forget. Nothing is sent back to the component: it cannot know whether the action
  succeeded, was cancelled by the user or was ignored by the host.
* The host application is responsible for giving the user feedback about the status of the action.
  The component doesn't need to (and can't) show success or error messages for these actions.
* Choose how to provide the document:
  * If the document is available on the client, send it as `content` together with its `fileName` and `mimeType`.
  * If it must be fetched from a server secured by the host's OIDC authentication, send a `url`
    (and optionally an `audience`). The host can then download it directly without loading it into memory first.
  * If the server uses any other security mechanism, download the document yourself and send it as `content`.
* Always make sure the file name (including extension) and mime type are correct, as the host relies on them.
* The component is responsible for assessing the security risks of exposing a document through these events.

## Upload

There is no upload event. Uploading documents is not handled by the host application:
use your own calls to your backend.

## Download

Dispatch a `download` event to let the host download a document onto the user's device.

The file name written to the device comes from `fileName` (client documents) or from the response headers
of the `url` (server documents). The host decides where the file ends up and informs the user about the result.

## Print

Dispatch a `print` event to send a document to a printer.

* The `title` is used as the name of the print job.
* Optionally set the `orientation` (`portrait` or `landscape`) of the printed document.

The host handles the printing process and any feedback to the user.

## Share

Dispatch a `share` event to share a document with others through the native sharing capabilities of the device.
(**ON HOLD**, see security notice)

* The `title` is used e.g. as the subject when sharing by mail.
* The optional `description` describes the document to the receiver, e.g. the mail body.
* The optional `dialogTitle` sets the title of the share dialog (Android only).

**SECURITY NOTICE:** sharing exposes personal (health) information outside the controlled environment of the
app, which makes it too easy for sensitive data to end up in the wrong hands.
Therefore, host applications (including the MAGS mobile app) **do not support sharing yet** and will ignore
`share` events (and the `share` action of the `view` event) until further notice.
Don't build functionality that depends on it.

## Preview

Dispatch a `view` event to display a document directly in the host application.

All mime types in `DocumentMimeType` can be previewed by the host. For any other type,
the component itself must handle the preview (or offer something else, like a download).

The `actions` property determines which controls the user gets in the viewer:

| Action | Behaviour |
| --- | --- |
| `download` | Lets the user download the document (see [Download](#download)). |
| `print` | Lets the user print the document (see [Print](#print)); use `printOrientation` to set the orientation. |
| `search` | Shows a text search box to search within the content of the document (e.g. a PDF or other text content). |
| `share` | Lets the user share the document (see [Share](#share)); use `shareDescription` to describe it. Currently not supported by hosts. |
| `zoom-to-fit` | Shows an icon button to reset the zoom so that the document fits the width of the container. |

* The list of actions may be empty. In that case the viewer only offers the default zoom in/out controls.
* Different hosts may handle actions differently. Be aware of the hosts your component integrates with and how they
handle actions.
