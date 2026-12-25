Ghostscript fingerprint probe files
====================================

Each file contains the same read-only PostScript fingerprint probe. Its page
prints only these fields:

Revision:
Language level:
Product:
SAFER present/value:
LockFilePermissions present:
Userparam LockFilePermissions:
PermitFileReading present:
PermitFileWriting present:

Magic names / format identification
------------------------------------
.eps   PostScript EPS; leading magic: %!PS-Adobe-3.0 EPSF-3.0
.epsf  PostScript EPSF alias; leading magic: %!PS-Adobe-3.0 EPSF-3.0
.epsi  EPSI-style extension; leading magic: %!PS-Adobe-3.0 EPSF-3.0
.epi   Application-dependent EPI extension; leading magic: %!PS-Adobe-3.0 EPSF-3.0
.ept   EPS-related extension; this file is plain EPS-style PostScript, NOT a
       full EPT TIFF-preview container. Leading magic: %!PS-Adobe-3.0 EPSF-3.0
.ps    PostScript; leading magic: %!PS-Adobe-3.0
.prn   Printer-output extension; interpretation depends on the driver. This
       sample is PostScript printer data; leading magic: %!PS-Adobe-3.0

Important
---------
An extension is not a reliable format signature. Ghostscript or a document
previewer may identify content from the bytes, metadata, or configured input
filter rather than the filename. In particular, .ept and .prn are not
universally standardized as plain PostScript files. The .ept sample here is
intentionally labeled as an EPS-style probe and should not be described as a
complete EPT container.

The probe uses /Courier findfont, which can trigger normal font-resource
lookup/loading. It does not intentionally invoke file, pipe, or command
operators, enumerate fonts, or change page-device settings.

Run only in a controlled test environment. Output can differ by Ghostscript
version, build, and security configuration.
