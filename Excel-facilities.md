**Stand Alone Excel Wrapper**

Under JRUBY it provides a high level wrapper around Apache POI

Usage:

```jruby
    excel = Excel.new()
    excel.create_worksheet( :name => "Info" )

    row = 0
    excel[row, 0] =  "START TIME"
    excel[row, 1] =  "END TIME"

    excel.create_worksheet( :name => 'Nacks' )  

    nacks.each_with_index do |x, i| excel[i, 0] = x  end

    excel.write('NackReport.xls')

```