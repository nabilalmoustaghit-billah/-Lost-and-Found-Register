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
        
