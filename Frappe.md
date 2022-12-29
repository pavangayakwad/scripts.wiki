### Make JS read the HTML file in the app

```
frappe.pages['mypage'].on_page_load = function(wrapper) {
     	new MyPage(wrapper);
}

MyPage = Class.extend({
	init: function(wrapper) {
		this.page = frappe.ui.make_app_page({
			parent: wrapper,
			title: 'MyPage',
			single_column: true
		});
		this.make();
	},
	make: function() {
		$(frappe.render_template("mypage", this)).appendTo(this.page.main);
	}
})
```