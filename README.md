class ItemReport:
    def __init__(self, report_id, report_type, category, color, location):
        self.report_id = report_id
        self.report_type = report_type
        self.category = category
        self.color = color
        self.location = location
        self.status = "Open"
        self.linked_id = None


class LostFoundRegister:
    def __init__(self):
        self.reports = {}

    def add_report(self, report_id, report_type, category, color, location):
        self.reports[report_id] = ItemReport(report_id, report_type, category, color, location)
class ItemReport:
    def __init__(self, rid, rtype, cat, col, loc):
        self.report_id = rid
        self.report_type = rtype
        self.category = cat
        self.color = col
        self.location = loc
        self.status = "OPEN"
        self.linked_report_id = None


class LostAndFoundSystem:
    def __init__(self):
        self.reports = {}

    def clean_text(self, text):
        return text.strip().lower()

    def add_report(self, rid, rtype, cat, col, loc):
        rid, rtype = rid.strip(), rtype.strip().upper()
        cat, col, loc = cat.strip(), col.strip(), loc.strip()
        if rid == "" or cat == "" or col == "" or loc == "" or rid in self.reports:
            return False, "Invalid or duplicate report."
        if rtype != "LOST" and rtype != "FOUND":
            return False, "Type must be Lost or Found."
        self.reports[rid] = ItemReport(rid, rtype, cat, col, loc)
        return True, "Added."

    def suggest_matches(self, lost_id):
        lost = self.reports.get(lost_id.strip())
        if lost is None or lost.report_type != "LOST" or lost.status != "OPEN":
            return False, "Invalid or closed Lost report.", []

        candidates = []
        l_cat, l_col, l_loc = self.clean_text(lost.category), self.clean_text(lost.color), self.clean_text(lost.location)
        for rep in self.reports.values():
            if rep.report_type == "FOUND" and rep.status == "OPEN" and self.clean_text(rep.category) == l_cat:
                score = 0
                if self.clean_text(rep.color) == l_col:
                    score += 2
                if self.clean_text(rep.location) == l_loc:
                    score += 1
                if score >= 1:
                    candidates.append((score, rep))

        for i in range(len(candidates)):
            for j in range(0, len(candidates) - i - 1):
                if candidates[j][0] < candidates[j + 1][0]:
                    temp = candidates[j]
                    candidates[j] = candidates[j + 1]
                    candidates[j + 1] = temp
        return True, "Checked.", candidates

    def confirm_match(self, lost_id, found_id):
        lost_rep = self.reports.get(lost_id.strip())
        found_rep = self.reports.get(found_id.strip())
        if lost_rep is None or found_rep is None:
            return False, "Report not found."
        if lost_rep.report_type != "LOST" or found_rep.report_type != "FOUND":
            return False, "Wrong report types."
        if lost_rep.status == "RESOLVED" or found_rep.status == "RESOLVED":
            return False, "Already resolved."

        lost_rep.status = "RESOLVED"
        found_rep.status = "RESOLVED"
        lost_rep.linked_report_id = found_rep.report_id
        found_rep.linked_report_id = lost_rep.report_id
        return True, "Matched."
    def confirm_match(self, lost_id, found_id):
        if lost_id not in self.reports or found_id not in self.reports:
            return False

        lost = self.reports[lost_id]
        found = self.reports[found_id]

        if lost.report_type.lower() != "lost" or found.report_type.lower() != "found":
            return False

        if lost.status != "Open" or found.status != "Open":
            return False

        lost.status = "Resolved"
        found.status = "Resolved"
        lost.linked_id = found_id
        found.linked_id = lost_id
        return True

