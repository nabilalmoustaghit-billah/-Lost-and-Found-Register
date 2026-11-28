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
