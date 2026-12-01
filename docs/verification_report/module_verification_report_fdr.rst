..
   # *******************************************************************************
   # Copyright (c) 2026 Contributors to the Eclipse Foundation
   #
   # See the NOTICE file(s) distributed with this work for additional
   # information regarding copyright ownership.
   #
   # This program and the accompanying materials are made available under the
   # terms of the Apache License Version 2.0 which is available at
   # https://www.apache.org/licenses/LICENSE-2.0
   #
   # SPDX-License-Identifier: Apache-2.0
   # *******************************************************************************

.. _module verification report review checklist:

Checklist Quality Work Product Review
=====================================

.. document:: Training module verification report formal Review
   :id: doc__training_module_verification_report_fdr
   :status: valid
   :version: 1
   :safety: ASIL_B
   :security: NO
   :realizes: wp__fdr_reports
   :tags: quality_management


.. note:: A lot of formal checks, defined in the process requirements, are implemented in the CI pipeline. So it's checked for example that all needed attributes of a document are filled out.
          Additional checks are needed and focussed on the content of the work products. Therefore the provided checklists can be used.

General plan review checklist template
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table:: General plan review checklist template
        :header-rows: 1
        :widths: 10,30,10,30,20

        * - Review Id
          - Acceptance criteria
          - passed [yes | no]
          - Remarks
          - Issue link
        * - PMP_00_00
          - Are the provided templates are used?
          - yes
          - Check folder templates / process description for available templates. Deviations need to have an approved argumentation by the CODEOWNER.
          - Instructions from the template have not been removed.
        * - PMP_00_01
          - Is the document up to date?
          - yes
          - Check with author if the document is still up to date. Consult also Github Issues for planned updates.
          - Brought to current template state in task 5.1-5.3.
        * - PMP_00_02
          - If there were changes related to the last release is there are related planning available?
          - yes
          - Look for related issues (improvement, bugfix, task) in the issue tracking system.
          - First release, no prior release to compare against.
        * - PMP_00_03
          - Is the status of the issues according to the document?
          - yes
          - Look in the status and also the history of the related issues.
          -
        * - PMP_00_04
          - Are there any open issues related to the last release?
          - no
          - Look description of last release.
          - No open issues found.
        * - PMP_00_05
          - Are all documents have the status "valid"?
          - yes
          - Needed for every release.
          - Status is valid (line 21).

.. needextend:: "c.this_doc()"
   :+tags: quality_management
