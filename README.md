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
class ItemReport:
    def __init__(self, rid, rtype, cat, col, loc):
        self.report_id, self.report_type, self.category, self.color, self.location = rid, rtype, cat, col, loc
        self.status, self.linked_report_id = "OPEN", None

class LostFoundRegister:
    def __init__(self):
        self.reports = {}
    def clean(self, s):
        return s.strip().lower()
    def add_report(self, rid, rtype, cat, col, loc):
        rid, rtype, cat, col, loc = rid.strip(), rtype.strip().upper(), cat.strip(), col.strip(), loc.strip()
        if not all([rid, cat, col, loc]) or rid in self.reports or rtype not in ("LOST", "FOUND"):
            return False, "Invalid or duplicate report."
        self.reports[rid] = ItemReport(rid, rtype, cat, col, loc)
        return True, "Added."
    def suggest_matches(self, lost_id):
        lost = self.reports.get(lost_id.strip())
        if not lost or lost.report_type != "LOST" or lost.status != "OPEN":
            return False, "Invalid or closed Lost report.", []
        lc, lcol, lloc = self.clean(lost.category), self.clean(lost.color), self.clean(lost.location)
        cands = []
        for rep in self.reports.values():
            if rep.report_type == "FOUND" and rep.status == "OPEN" and self.clean(rep.category) == lc:
                s = (2 if self.clean(rep.color) == lcol else 0) + (1 if self.clean(rep.location) == lloc else 0)
                if s >= 1:
                    cands.append((s, rep))
        for i in range(len(cands)):
            for j in range(len(cands) - i - 1):
                if cands[j][0] < cands[j + 1][0]:
                    cands[j], cands[j + 1] = cands[j + 1], cands[j]
        return True, "Checked.", cands
    def confirm_match(self, lost_id, found_id):
        l, f = self.reports.get(lost_id.strip()), self.reports.get(found_id.strip())
        if not l or not f or l.report_type != "LOST" or f.report_type != "FOUND" or "RESOLVED" in (l.status, f.status):
            return False, "Invalid match."
        l.status = f.status = "RESOLVED"
        l.linked_report_id, f.linked_report_id = f.report_id, l.report_id
        return True, "Matched."
    def search_reports(self, loc, cat):
        lc, cc = self.clean(loc), self.clean(cat)
        if not lc and not cc:
            return False, "Enter a location or category.", []
        res = [r for r in self.reports.values() if (not lc or self.clean(r.location) == lc) and (not cc or self.clean(r.category) == cc)]
        return (False, "No matching reports.", []) if not res else (True, "Found.", res)
    def count_reports(self):
        return sum(r.status == "OPEN" for r in self.reports.values()), sum(r.status == "RESOLVED" for r in self.reports.values())
    def unmatched_lost_reports(self):
        return [r for r in self.reports.values() if r.report_type == "LOST" and r.status == "OPEN"]

def print_report(rep):
    link = f" -> {rep.linked_report_id}" if rep.linked_report_id else ""
    print(f"[{rep.report_id}] {rep.report_type} | {rep.category} | {rep.color} | {rep.location} | {rep.status}{link}")

def run_program():
    reg = LostFoundRegister()
    for a in [("L1","Lost","Backpack","Black","Library"),("L2","Lost","Keys","Silver","Cafeteria"),("F1","Found","Backpack","BLACK","library"),("F2","Found","Backpack","Blue","Library"),("F3","Found","Backpack","Black","Gym")]:
        reg.add_report(*a)
    while True:
        c = input("\n1:Add 2:Suggest 3:Confirm 4:Search 5:Summary 6:All 0:Exit > ").strip()
        if c == "1": print(reg.add_report(input("ID: "), input("Type: "), input("Cat: "), input("Col: "), input("Loc: "))[1])
        elif c == "2":
            ok, msg, cands = reg.suggest_matches(input("Lost ID: "))
            print(msg if not ok else ("None" if not cands else "\n".join(f"{r.report_id} ({s})" for s, r in cands)))
        elif c == "3": print(reg.confirm_match(input("Lost ID: "), input("Found ID: "))[1])
        elif c == "4":
            ok, msg, res = reg.search_reports(input("Loc: "), input("Cat: "))
            if not ok: print(msg)
            for r in res: print_report(r)
        elif c == "5":
            o, r = reg.count_reports(); unm = reg.unmatched_lost_reports()
            print(f"Open:{o} Resolved:{r} Unmatched:{len(unm)}")
            for rep in unm: print_report(rep)
        elif c == "6":
            for rep in reg.reports.values(): print_report(rep)
        elif c == "0": break
        else: print("Invalid.")
run_program()
