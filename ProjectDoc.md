# 📄 Report Menu Update Request — PRLUpdateReportMenu

**Author:** Dan Zabinski
**Date Created:** November 17, 2025  
**Customization Project:** PRLUpdateReportMenu  
**Purpose:** Streamline report access by replacing base currency reports with multi-currency versions across relevant screens.

---


## 🧾 Request Summary

We would like to update the report availability across several Acumatica screens to include only the **multi-currency versions** of the reports. The **base currency versions** should be removed to avoid redundancy and confusion.

## ✅ Action Taken

A customization project named **`PRLUpdateReportMenu`** was created to implement this change. The following steps were completed:

1. **Removed** all base currency report actions from the relevant screens.
2. **Added** the multi-currency versions of the reports as **actions** using the **Customization Project Editor**.
3. Each report was:
   - Assigned to the appropriate screen via the **Actions tab**
   - Configured with the correct **Destination Screen ID**
   - (Optional) Parameter mappings were added where applicable

## 🧩 Notes

- The new reports appear in the **three-dot Reports menu** or **Actions dropdown**, depending on the screen’s workflow configuration.
- Visibility and enablement conditions may be added via **Workflow Editor** to match built-in behavior (e.g., only show when `VendorID` is populated).

## 📌 Next Steps

- Confirm that all multi-currency reports are functioning as expected.
- Validate that no base currency reports remain in the UI.
- Optionally, apply **workflow-based visibility rules** for cleaner UX.
